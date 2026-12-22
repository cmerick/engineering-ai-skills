# DTOs, mapeamento e contratos da API

Referência da Skill [java-springboot](../SKILL.md).

Os nomes, formatos e formas de mapeamento descritos como observados são alternativas válidas para módulos com a mesma convenção. Os exemplos usam nomes fictícios.

## 1. Nomes e formato dos DTOs

| Convenção | Nomes observados | Formato |
| --- | --- | --- |
| Camadas técnicas | `*Request` para criação, `*Update` para atualização, `*SearchRequest` para filtros, `*Response` para saída | Classes Lombok com `@Data`, `@NoArgsConstructor`, `@AllArgsConstructor` e `@Builder` |
| Camadas com facade | `*SearchRequest`, `*ListResponse`, `*Response`, `*RegisterRequest`, `*UpdateRequest` | Classes Lombok |
| Hexagonal | `*DTO` para resposta, `*SearchDTO`, `*RegisterDTO`, `*UpdateDTO` | Classes Lombok, com records em parte dos arquivos |
| Consultas com envelope | respostas de consulta que implementam um envelope comum | Records |

Obrigatório: use a convenção de nomes e o formato do módulo em que o DTO será criado.

Variações observadas: atualização com sufixo `UpdateRequest`, reutilização do mesmo request na criação e na atualização, e requests de autenticação ou autorização com sufixo `Request` em módulos que usam o sufixo `DTO` nos demais recursos.

Localização:

- Camadas técnicas: `models/dtos/<recurso>/`.
- Hexagonal: `<subdominio>/api/dto/`.

Em módulos hexagonais, os objetos de entrada e saída da aplicação podem ficar no domínio como records separados dos DTOs, por exemplo `CadastroRegister`, `CadastroUpdate` e `CadastroSearch`.

## 2. Conteúdo dos DTOs

Padrões recomendados:

- Inclua na resposta os campos necessários ao consumidor do contrato.
- Mantenha credenciais e dados internos fora das respostas que não precisam deles.
- Mantenha DTOs independentes de anotações e tipos de persistência.

Abordagens a evitar, observadas como pontos de revisão:

- resposta de detalhe que inclui senha de integração, mesmo quando a resposta de listagem omite esse campo;
- resposta de chave de integração que inclui `client_id` e `client_secret`;
- resposta que inclui identificador interno do cliente no provedor de identidade sem necessidade do consumidor;
- request que recebe do cliente o identificador do autor da operação, gravado pelo service;
- DTOs que importam tipos ou anotações de persistência sem utilizá-los.

Respostas tipadas são o padrão recomendado. Respostas podem declarar `Map<String, Object>` para preservar o formato de um contrato legado. Use mapa somente quando o contrato existente exigir conteúdo sem estrutura declarada.

DTOs podem implementar uma interface compartilhada que identifica o titular do recurso. Essa interface permite verificar o vínculo com o titular nas expressões de autorização.

## 3. Alternativas de mapeamento

### 3.1 ModelMapper

Alternativa válida em módulos que já usam ModelMapper. A configuração pode definir correspondência estrita:

```java
modelMapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);
```

Componente por recurso:

```java
@Component
@RequiredArgsConstructor
public class CadastroMapper {

    private final ModelMapper modelMapper;

    public CadastroResponse map(Cadastro entityToMap) {
        return modelMapper.map(entityToMap, CadastroResponse.class);
    }

    public List<CadastroResponse> map(Collection<Cadastro> entityToMap) {
        if (entityToMap == null) {
            return List.of();
        }
        return entityToMap.stream().map(this::map).toList();
    }
}
```

A conversão automática pode ir da entidade para a resposta, enquanto a criação da entidade a partir do request é manual, com builder no service, e a atualização usa setters.

Característica: a correspondência depende dos nomes dos campos. Um campo da resposta sem origem correspondente na entidade permanece sem valor. Campos de apresentação adicionais podem ser preenchidos depois no service.

Uso: módulos que já usam ModelMapper, para conversões em que os nomes de origem e destino correspondem.

### 3.2 MapStruct entre entidade e DTO

Alternativa válida quando o mapper:

- gera respostas de listagem e de detalhe a partir da entidade;
- converte campos armazenados como texto separado por vírgulas em listas;
- cria a entidade a partir do request de cadastro, ignorando identificador e campos definidos pelo servidor;
- atualiza a entidade a partir do request de atualização, ignorando valores nulos com `NullValuePropertyMappingStrategy.IGNORE`.

Uso: módulos em que o service trabalha com a entidade de persistência e o mapper converte entre entidade e DTO. A estratégia de ignorar nulos na atualização implementa atualização parcial; confirme se essa é a regra do recurso.

### 3.3 MapStruct separado para persistência e HTTP

Alternativa válida em módulos hexagonais.

| Mapper | Conversão | Consumidor |
| --- | --- | --- |
| `*Mapper` | entidade JPA ↔ domínio | adapter de persistência |
| `*DTOMapper` | DTO HTTP ↔ domínio | controller |

```java
@Mapper(componentModel = "spring")
public interface CadastroDTOMapper {

    CadastroDTO dto(Cadastro domain);

    CadastroSearch domain(CadastroSearchDTO dto);

    @Mapping(target = "nomeResponsavel", source = "usuarioPrincipal.nome")
    @Mapping(target = "emailResponsavel", source = "usuarioPrincipal.email")
    CadastroRegister domain(CadastroRegisterDTO dto);

    CadastroUpdate domain(CadastroUpdateDTO dto);
}
```

O mapper de persistência converte a entidade e seus relacionamentos no objeto de domínio. Na criação da entidade, pode ignorar identificador, versão, status, identificadores de integração e datas, e definir em `@AfterMapping` o status inicial e valores padrão.

Uso: módulos hexagonais que separam domínio, entidade e DTO. Valores definidos pelo servidor, como status inicial e identificador, ficam fora dos campos copiados da entrada.

### 3.4 Mapeamento manual

Alternativa válida quando o mapper:

- recebe a entidade e dados adicionais e copia os campos com builder;
- extrai identificadores de responsáveis a partir de um relacionamento;
- converte representações recebidas de um sistema externo.

Uso: respostas que combinam dados de origens diferentes ou exigem transformação que o mapeamento por nome não expressa.

## 4. Critérios de escolha

1. Use a biblioteca e o tipo de mapper já adotados no módulo.
2. Quando o módulo separa domínio e entidade, mantenha a conversão de persistência no `*Mapper` e a conversão HTTP no `*DTOMapper`.
3. Quando a resposta precisa de dados que não pertencem ao objeto de origem, use mapeamento explícito ou enriquecimento no local adotado pelo módulo.
4. Declare no mapper os campos que devem ser ignorados na entrada, como identificadores e estados controlados pelo servidor.
5. Ao atualizar, confirme se campos ausentes devem ser preservados ou substituídos. Uma atualização pode ignorar textos em branco e referências nulas, enquanto outra pode atribuir os valores recebidos diretamente.

## 5. Enriquecimento de respostas

Abordagem a evitar: consultar dados relacionados individualmente para cada item de uma lista. Esse padrão gera consultas N+1, cujo custo cresce com o tamanho da lista.

Padrão recomendado: obtenha os dados relacionados de uma lista por consulta agrupada ou por carregamento definido na consulta, quando o volume puder crescer. Um adapter pode, por exemplo, carregar contatos em lote com um método como `findByCadastroIdIn`.
