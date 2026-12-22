---
name: clean-architecture
description: Orienta a implementação, a manutenção e a revisão de código organizado segundo Clean Architecture e arquitetura hexagonal, com separação entre domínio, casos de uso, ports e adapters. Utilize ao criar ou alterar casos de uso, serviços de aplicação, objetos de domínio, ports, adapters de persistência e de integração, controllers e mapeamentos entre camadas, ou ao revisar dependências entre camadas e violações da regra de dependência em módulos que adotam essa organização.
---

# Clean Architecture

## Objetivo

Implementar e manter código em módulos que adotam Clean Architecture ou arquitetura hexagonal, preservando a separação entre domínio, casos de uso e detalhes de infraestrutura e a direção das dependências definida pelo módulo.

Esta Skill trata da organização interna de um módulo em camadas com dependências voltadas para o domínio e os casos de uso. As decisões de arquitetura do sistema, como divisão em módulos e comunicação entre contextos, pertencem à Skill [Arquitetura de software](../software-architecture/SKILL.md). Os princípios de design de classes pertencem à Skill [Design de software](../software-design/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou alteração de casos de uso e serviços de aplicação em módulos com organização hexagonal ou Clean Architecture.
- Criação ou alteração de objetos de domínio e de suas regras.
- Definição de ports para persistência, integrações externas e publicação de eventos.
- Implementação de adapters que acessam banco de dados, sistemas externos, arquivos ou mensageria.
- Implementação de controllers e outros pontos de entrada que chamam os casos de uso.
- Mapeamento entre DTOs HTTP, objetos de domínio e entidades de persistência.
- Revisão de dependências entre camadas e de violações da separação adotada.
- Testes de casos de uso com ports simuladas.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique a organização adotada pelo módulo alterado, conforme [Organização do módulo](#organização-do-módulo).
2. Identifique os nomes das camadas e dos pacotes usados pelo módulo, como `api`, `app`, `domain` e `infra`.
3. Localize um caso de uso semelhante e observe o fluxo entre controller, serviço de aplicação, domínio, port e adapter.
4. Verifique se os serviços de aplicação são interfaces com implementação separada.
5. Verifique como os dados são convertidos entre DTO HTTP, domínio e entidade de persistência.
6. Verifique se existem testes ou ferramentas que validam as dependências entre camadas ou módulos.
7. Identifique as regras do projeto sobre dependências permitidas.

Obrigatório: siga a organização do módulo alterado. Introduzir Clean Architecture ou arquitetura hexagonal em um módulo organizado de outra forma é uma mudança arquitetural e depende de decisão explícita.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver mudança arquitetural relevante, quebra de contrato ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o módulo em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Princípios

Clean Architecture e arquitetura hexagonal compartilham a separação entre as regras de negócio e os detalhes técnicos, como interface HTTP, banco de dados e sistemas externos.

Regra de dependência: as dependências do código-fonte apontam das camadas externas para as camadas internas. As camadas internas não conhecem as camadas externas.

Inversão de dependência: quando um caso de uso precisa de persistência ou de integração externa, ele depende de uma interface definida na camada interna, chamada port. A implementação dessa interface, chamada adapter, fica na camada externa e depende da port.

Consequências:

- as regras de negócio podem ser testadas sem banco de dados, servidor HTTP ou sistemas externos;
- a troca de um detalhe de infraestrutura, como o mecanismo de persistência, afeta o adapter correspondente;
- os contratos externos, como DTOs HTTP, podem mudar sem alterar o domínio, desde que o mapeamento seja atualizado.

## Organização do módulo

Padrão observado: organização hexagonal por subdomínio.

```text
api/controller → app/*Service → app/impl/*ServiceImpl → app/port/*Port → infra/*Adapter
```

Estrutura observada de um subdomínio:

```text
cadastro/
  api/controller/
  api/dto/
  app/
  app/impl/
  app/port/
  domain/
  infra/
  infra/persistence/
```

Convenções observadas nesse modelo:

- o controller depende da interface de serviço e de um mapper de DTO;
- o serviço de aplicação depende de ports para persistência e integrações;
- o adapter implementa a port e acessa o repositório de persistência ou outro mecanismo;
- o domínio pode usar records e expor métodos de regra ou de enriquecimento imutável, como `withXxx`.

Outras organizações observadas, que não seguem essa separação:

| Organização | Fluxo |
| --- | --- |
| Camadas técnicas | Controller → Service → Repository → banco de dados, com services concretos. |
| Camadas com facade | Controller → Facade → Service → Repository. |
| Controller e service | Controller que delega a um service, em aplicações pequenas ou conectores. |
| Módulos funcionais | Rota → validação → controller → service → repository → ORM → banco de dados. |

Essas organizações são alternativas válidas nos módulos que as adotam. Nelas, aplique as convenções do próprio módulo. As orientações de separação desta Skill se aplicam aos módulos que adotam a organização hexagonal ou Clean Architecture.

Nomes de camadas podem variar entre projetos, como `application`, `usecase`, `ports` e `adapters`. Use os nomes adotados pelo módulo.

## Responsabilidades das camadas

| Camada | Responsabilidade |
| --- | --- |
| Domínio | Conceitos e regras de negócio independentes de entrega e de infraestrutura. |
| Aplicação | Casos de uso que coordenam o domínio e as ports, incluindo validação de regras da aplicação e delimitação de transações quando o módulo a define nessa camada. |
| Ports | Interfaces de que a aplicação depende para persistência, integrações, eventos e outros recursos externos. |
| Adapters de entrada | Pontos de entrada, como controllers HTTP, consumidores de mensagens e jobs, que convertem a entrada e chamam os casos de uso. |
| Adapters de saída | Implementações das ports que acessam banco de dados, sistemas externos, arquivos ou mensageria. |

Padrões recomendados:

- Mantenha no domínio as regras que pertencem aos conceitos do negócio.
- Mantenha nos casos de uso a coordenação das etapas da operação.
- Mantenha nos adapters de entrada a conversão entre o formato externo e os objetos aceitos pelo caso de uso.
- Mantenha nos adapters de saída a conversão entre o domínio e o formato do mecanismo externo.

## Dependências entre camadas

Obrigatório em módulos que adotam a separação hexagonal:

- A camada de aplicação permanece independente de classes de infraestrutura.
- A camada de aplicação permanece independente dos DTOs HTTP.
- O domínio permanece independente dos DTOs da API e das entidades de persistência.
- O serviço de aplicação depende das interfaces de port, e não das implementações concretas, quando essas interfaces existem.
- O controller depende da interface de serviço quando o módulo define essa interface.

Abordagens a evitar nesse modelo:

- serviço de aplicação que importa ou devolve DTO HTTP;
- serviço de aplicação que depende de classe de infraestrutura;
- serviço de aplicação que recebe tipos específicos de upload HTTP;
- serviço de aplicação que usa diretamente entidade e repositório JPA;
- serviço de aplicação que injeta implementação concreta quando existe interface;
- serviço de aplicação que recebe objetos da requisição HTTP;
- domínio que importa classes de framework de persistência ou de transporte HTTP, quando o módulo mantém o domínio independente desses detalhes.

Quando um módulo existente apresentar algum desses desvios, registre-o como ponto de revisão. Corrija o desvio quando a correção fizer parte da solicitação ou estiver relacionada à alteração. Não refatore fluxos não relacionados sem necessidade.

Alternativa observada em outras organizações: services que trabalham com entidades de persistência e DTOs. Essa forma permanece válida nos módulos organizados por camadas técnicas.

## Domínio

Padrões recomendados:

- Represente os conceitos do domínio com os tipos adotados pelo módulo, como records.
- Coloque no objeto de domínio as regras que dependem somente de seu próprio estado, quando o módulo adota esse estilo.
- Use métodos de enriquecimento imutável, como `withXxx`, para anexar dados de leitura a objetos imutáveis, quando o módulo adota essa forma.
- Expresse estados e erros do domínio com os tipos definidos pelo módulo.

## Casos de uso

Padrões recomendados:

- Defina cada caso de uso em torno de uma operação da aplicação.
- Receba e devolva objetos do domínio ou objetos de entrada e saída da aplicação, conforme a convenção do módulo.
- Dependa de ports para acessar recursos externos.
- Execute a validação das regras da aplicação no ponto definido pelo módulo, como validadores próprios da camada de aplicação.
- Defina a fronteira transacional no caso de uso quando o módulo a define nessa camada, reunindo as gravações que precisam permanecer consistentes.
- Publique eventos pelo mecanismo de publicação adotado pelo módulo, por meio de port quando existir.

## Ports e adapters

Padrões recomendados:

- Defina as ports em termos das necessidades do caso de uso, com tipos do domínio.
- Evite expor nas ports tipos específicos do mecanismo externo, como entidades de persistência, clientes HTTP ou tipos de upload.
- Implemente cada port em um adapter da camada de infraestrutura.
- Converta no adapter os tipos do mecanismo externo para os tipos do domínio.
- Trate no adapter as falhas específicas do mecanismo externo e converta-as nos erros definidos pela aplicação, quando o módulo adotar essa forma.
- Mantenha adapters de integração com sistemas externos separados dos adapters de persistência, seguindo a organização do módulo.

Para arquivos recebidos por upload, converta no adapter de entrada o tipo específico de upload em um tipo aceito pelo caso de uso, como conteúdo e metadados do arquivo.

## Mapeamento entre modelos

Padrão observado em módulos hexagonais: mapeamento separado para persistência e para HTTP.

| Mapper | Conversão | Local |
| --- | --- | --- |
| Mapper de persistência | Entidade de persistência ↔ domínio | Adapter de persistência |
| Mapper de DTO | DTO HTTP ↔ domínio | Controller |

Padrões recomendados:

- Mantenha a conversão de persistência no adapter de persistência e a conversão HTTP no adapter de entrada.
- Ignore na criação os campos definidos pelo servidor, como identificador, versão, status inicial e datas, conforme o mapeamento existente.
- Anexe dados de leitura ao objeto de domínio antes do mapeamento para a resposta, quando o módulo usa enriquecimento no domínio.

## Fronteiras entre módulos

Quando o módulo faz parte de um monólito modular:

- Respeite as dependências permitidas entre módulos.
- Não dependa de pacotes de infraestrutura de outro módulo.
- Use as interfaces públicas, as interfaces nomeadas ou os eventos definidos para comunicação entre módulos.

Os detalhes de organização do sistema em módulos pertencem à Skill [Arquitetura de software](../software-architecture/SKILL.md).

## Complexidade proporcional

Padrões recomendados:

- Siga a quantidade de camadas e de abstrações já usada pelo módulo.
- Evite criar interfaces, camadas ou mapeamentos adicionais sem necessidade relacionada à organização adotada ou a um requisito.
- Em aplicações pequenas que não adotam essa separação, mantenha a estrutura existente.

Abordagem a evitar: abstrações prematuras ou excessivas que aumentam a complexidade sem benefício para o módulo.

## Testes

Padrões recomendados:

- Teste casos de uso com as ports simuladas, verificando as regras e a coordenação da operação.
- Teste objetos de domínio e suas regras de forma isolada.
- Teste adapters quando o comportamento depender do mecanismo externo, como mapeamento de persistência ou integração.
- Preserve os testes que verificam a estrutura de módulos, quando o projeto os possui.

## Diretrizes

### Obrigatórias

- Siga a organização e os nomes de camadas do módulo alterado.
- Não introduza Clean Architecture ou arquitetura hexagonal em módulos com outra organização sem decisão explícita.
- Em módulos hexagonais, mantenha a aplicação independente de infraestrutura e de DTOs HTTP, e o domínio independente de DTOs e entidades de persistência.
- Em módulos hexagonais, faça os serviços de aplicação dependerem das ports quando elas existirem.
- Respeite as dependências permitidas entre módulos.
- Crie ou atualize testes do comportamento alterado e execute as validações aplicáveis, informando o que não foi executado e o motivo.

### Recomendações

- Mantenha as conversões entre modelos nos mappers das camadas correspondentes.
- Defina ports em termos do domínio.
- Registre desvios existentes da separação adotada como pontos de revisão.
- Evite abstrações além das exigidas pela organização do módulo.

## Procedimento

1. Identifique a organização do módulo e confirme se ele adota a separação hexagonal ou Clean Architecture.
2. Localize um caso de uso semelhante e siga seu fluxo.
3. Aplique a precedência das orientações quando houver divergência.
4. Implemente ou altere o domínio e o caso de uso com tipos internos.
5. Defina ou reutilize ports para os recursos externos necessários.
6. Implemente os adapters e os mapeamentos correspondentes.
7. Conecte o adapter de entrada ao caso de uso.
8. Revise as dependências entre camadas e entre módulos.
9. Crie ou atualize os testes.
10. Execute os testes e o build e informe o que foi alterado, as validações e as pendências.

## Exemplos

Exemplo fictício de port de persistência definida com tipos do domínio:

```java
public interface CadastroRepositoryPort {
    Cadastro salvar(Cadastro cadastro);
    Optional<Cadastro> buscarPorId(UUID id);
    boolean existePorDocumento(String documento);
}
```

Exemplo fictício de caso de uso que depende da port:

```java
@Service
@RequiredArgsConstructor
public class CadastroServiceImpl implements CadastroService {

    private final CadastroRepositoryPort repository;
    private final CadastroRegisterValidator validator;

    @Override
    @Transactional
    public Cadastro registrar(CadastroRegister dados) {
        validator.validate(dados);
        if (repository.existePorDocumento(dados.documento())) {
            throw new ConflictException("Documento já cadastrado");
        }
        return repository.salvar(Cadastro.novo(dados));
    }
}
```

Exemplo fictício de adapter de persistência que implementa a port e converte a entidade:

```java
@Component
@RequiredArgsConstructor
public class CadastroRepositoryAdapter implements CadastroRepositoryPort {

    private final CadastroEntityRepository repository;
    private final CadastroMapper mapper;

    @Override
    public Cadastro salvar(Cadastro cadastro) {
        return mapper.toDomain(repository.save(mapper.toEntity(cadastro)));
    }

    @Override
    public Optional<Cadastro> buscarPorId(UUID id) {
        return repository.findById(id).map(mapper::toDomain);
    }

    @Override
    public boolean existePorDocumento(String documento) {
        return repository.existsByDocumento(documento);
    }
}
```

Exemplo fictício de controller que converte o DTO e chama a interface de serviço:

```java
@PostMapping
public ResponseEntity<CadastroDTO> registrar(@RequestBody CadastroRegisterDTO request) {
    Cadastro cadastro = service.registrar(mapper.toDomain(request));
    return ResponseEntity.status(HttpStatus.CREATED).body(mapper.toDTO(cadastro));
}
```

Os exemplos usam Java e nomes fictícios. Aplique os mesmos princípios com a linguagem, o framework e as convenções do módulo alterado.

## Validação

- O fluxo da alteração segue a organização do módulo.
- Em módulos hexagonais, a camada de aplicação não importa classes de infraestrutura, DTOs HTTP, entidades de persistência nem objetos da requisição HTTP.
- O domínio não depende de DTOs da API nem de entidades de persistência.
- Os serviços de aplicação dependem das ports.
- As conversões entre DTO, domínio e entidade ocorrem nos mappers correspondentes.
- As dependências entre módulos respeitam as dependências permitidas.
- Os testes dos casos de uso e dos comportamentos alterados passam.
- Os testes de estrutura de módulos continuam válidos, quando existirem.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Princípios de design de classes e responsabilidades | [software-design](../software-design/SKILL.md) |
| Arquitetura do sistema, módulos e comunicação entre contextos | [software-architecture](../software-architecture/SKILL.md) |
| Implementação em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Implementação em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [The Clean Architecture, Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture, Alistair Cockburn](https://alistair.cockburn.us/hexagonal-architecture/)
- [Arquitetura e convenções no Java e Spring Boot](../../backend/java-springboot/references/arquitetura-e-convencoes.md)
- [Node.js e TypeScript](../../backend/nodejs-typescript/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
