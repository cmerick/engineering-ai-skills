# Arquitetura e convenções de desenvolvimento

Referência da Skill [java-springboot](../SKILL.md).

As organizações descritas nesta referência são padrões observados. Ao alterar uma aplicação, siga a organização que ela já adota. Os exemplos usam nomes genéricos, como `Cadastro`, `Recurso` e `Cliente`.

## 1. Abordagens de organização

### 1.1 Camadas técnicas

Fluxo recorrente:

```text
Controller → Service → Repository → PostgreSQL
```

O service é uma classe concreta anotada com `@Service`. Ele contém as regras, acessa o repository Spring Data e usa o mapper para produzir a resposta das consultas.

Organização típica dos pacotes: `controller`, `service`, `persistence/entities`, `persistence/repository`, `persistence/specifications`, `models/dtos/<recurso>` e `models/mappers`.

Vantagem: o caminho de uma operação é previsível e uniforme entre os cadastros.

Limitação: services de fluxos complexos podem acumular orquestração, integração externa e montagem de mensagens. Classes de serviço com centenas de linhas, como cerca de 400 a 460 linhas, indicam acúmulo de responsabilidades.

Uso: alterações em módulos que já seguem pacotes por camada técnica e services concretos.

### 1.2 Camadas com facade

Fluxo:

```text
Controller → Facade → Service → Repository/Entity
```

A facade pode executar a validação de entrada, por exemplo com SentinelFlow, e chamar o service.

Em uma mesma aplicação, parte dos controllers pode injetar facade enquanto outros chamam o service diretamente.

Uso: recursos que já passam pela facade. Ao alterar um recurso que chama o service diretamente, mantenha o fluxo desse recurso, incluindo o ponto em que a validação ocorre.

### 1.3 Hexagonal por subdomínio

Fluxo recorrente:

```text
api/controller → app/*Service → app/impl/*ServiceImpl → app/port/*Port → infra/*Adapter
```

Convenção para os módulos que adotam essa organização:

- O controller depende da interface `*Service`.
- O serviço de aplicação depende de `*Port` para persistência e integrações.
- O adapter implementa a port e acessa o repositório Spring Data ou outro mecanismo.
- A camada `app` permanece independente de classes de `infra` e de DTOs HTTP.
- O domínio permanece independente de DTOs da API e de entidades JPA.

Os desvios dessa convenção estão na seção [Dependências entre camadas](#dependências-entre-camadas).

Estrutura de um subdomínio:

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

O domínio pode usar records como forma predominante.

Uso: módulos que já adotam essa separação. A introdução dessa estrutura em um módulo organizado por camadas é uma mudança arquitetural e depende de decisão explícita.

### 1.4 Módulos por contexto e Spring Modulith

Um monólito modular pode separar contextos em módulos Maven, com nomes como `<contexto>` ou prefixos como `domain-<contexto>` e `bc-<contexto>`, reunidos em um único deploy por um módulo de composição.

Os limites são declarados com `@ApplicationModule` e `allowedDependencies`. Pacotes expostos a outros módulos recebem `@NamedInterface`.

Um teste de aplicação pode verificar os módulos com `ApplicationModules.of(Application.class).verify()`.

Contratos de eventos compartilhados podem ficar em módulos próprios, como `<contexto>-events`.

Padrões recomendados para projetos que usam Modulith:

- Respeite `allowedDependencies` ao adicionar dependência entre módulos.
- Consuma de outro módulo os pacotes expostos por interface nomeada ou pela API pública desse módulo.
- Coloque eventos consumidos por outros módulos no módulo de eventos correspondente, quando essa separação existir.
- Mantenha a comunicação interna por interfaces de aplicação ou eventos quando o projeto adota esse modelo. Clientes HTTP, como OpenFeign, podem permanecer restritos às integrações com sistemas externos.

### 1.5 Processamento por job e etapa

Padrão observado em módulos de processamento em lote. O código é organizado por job, e cada job separa suas etapas em subpacotes, como configuração, auditoria, leitura, deduplicação, divisão, carga, troca de tabelas, índice e finalização.

Uma configuração de job com Spring Batch pode encadear essas etapas e ser ativada por `@ConditionalOnProperty`. Esses módulos podem não possuir controllers REST.

Uso: alterações em jobs que já seguem essa separação, mantendo a divisão por job e etapa.

### 1.6 Legado com controller concentrado

Padrão observado em aplicações legadas: um controller usa `@Controller`, estende uma classe-base de operações e injeta por campo, com `@Autowired`, vários serviços.

Uma classe-base de controller pode preencher o envelope de resposta, com identificador, código e mensagem, e converter exceções em códigos de retorno.

Essas aplicações podem usar versões antigas, como Java 8 e Spring Framework 4.3, com APIs `javax.servlet`.

Uso: manutenção desse legado, preservando sua estrutura, suas versões e o contrato de retorno existente.

### 1.7 Controller e service

Padrão observado em aplicações pequenas ou conectores: o controller expõe poucos endpoints e injeta um service, sem divisão hexagonal.

Uso: alterações nessas aplicações, seguindo a divisão entre controller e service existente e as versões de Java e Spring Boot que elas utilizam.

## 2. Controllers

Padrões observados:

- `@RestController`;
- injeção por construtor com `@RequiredArgsConstructor`;
- retorno `ResponseEntity`;
- identificador recebido por `@PathVariable`, exceto contratos que preservam identificador por parâmetro de consulta;
- filtros de listagem recebidos como objeto, vinculados à query string;
- `@PreAuthorize` nos endpoints que exigem autoridade.

Obrigatório: siga o status e o formato de caminho do recurso equivalente no mesmo módulo.

Convenção observada em cadastros:

| Operação | Método e caminho | Status |
| --- | --- | --- |
| Listar | `GET` na raiz do recurso | 200 |
| Consultar por identificador | `GET {id}` | 200 |
| Criar | `POST` na raiz | 201, com o DTO criado |
| Atualizar | `PUT {id}` | 204 |
| Ativar | `PUT {id}/ativar` | 202 |
| Inativar logicamente | `DELETE {id}/inativar` | 202 |

Exemplo de controller hexagonal, com nomes fictícios:

```java
@PostMapping
@PreAuthorize(AUTHORITIES)
public ResponseEntity<CadastroDTO> register(@RequestBody CadastroRegisterDTO request)
        throws ValidatorException {
    var saved = service.register(mapper.domain(request));
    return ResponseEntity.status(HttpStatus.CREATED).body(mapper.dto(service.getById(saved.id())));
}

@PutMapping("{id}")
@PreAuthorize(AUTHORITIES_OWN)
public ResponseEntity<Void> update(@PathVariable("id") UUID id,
                                   @RequestBody CadastroUpdateDTO request) throws ValidatorException {
    service.update(id, mapper.domain(request));
    return ResponseEntity.noContent().build();
}
```

Exemplo de controller em camadas:

```java
@PostMapping
@PreAuthorize("hasAnyAuthority('cadastro-write')")
public ResponseEntity<CadastroResponse> register(@RequestBody CadastroRequest request) {
    var entity = this.service.register(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(this.mapper.map(entity));
}
```

Nesse segundo exemplo, o service devolve a entidade e o controller converte para o DTO. Em outros recursos, o service pode devolver o DTO. Ao estender um recurso, mantenha o local de conversão usado por ele. Para um recurso novo, use o local predominante nos recursos recentes do módulo.

Contratos que podem existir por compatibilidade com consumidores anteriores:

- caminhos como `interno/recurso/all` e `interno/recurso/byId?id=`, com `POST` e `PUT` devolvendo 200;
- consulta por código no caminho, como `GET /consulta/{codigo}`, com envelope contendo `uid`, `codigo` e `mensagem`;
- prefixo `/api/v{version}` acrescentado por configuração de versionamento, enquanto os controllers declaram o caminho sem esse prefixo.

Preserve esses contratos quando o recurso alterado já os utiliza.

Caminhos compostos costumam usar hífen, como `cadastros/recurso-recorrente`. Caminhos em camelCase são uma variação. Siga a forma usada pelos recursos equivalentes.

## 3. Services

### Camadas técnicas

Convenções observadas em services de cadastro:

- `findAll` combina Specifications e devolve entidades para uso interno;
- `getAll` mapeia o resultado de `findAll` para DTOs;
- `findById` devolve `Optional<Entidade>`;
- `getById` lança `NotFoundException` quando o registro não existe e devolve o DTO;
- `register`, `update`, `ativarById` e `inativarById` usam `@Transactional(rollbackOn = Throwable.class)` de `jakarta.transaction.Transactional`;
- ativação e inativação rejeitam a repetição do status vigente com `BadRequestException`.

### Hexagonal

A interface `*Service` fica em `app/` e a implementação `*ServiceImpl` fica em `app/impl/`.

A implementação pode concentrar validação por `*Validator`, verificação de duplicidade com `ConflictException`, transações com `@Transactional(rollbackFor = Throwable.class)`, publicação de eventos e transições de status.

Records de domínio podem receber dados adicionais por métodos `withXxx`, que criam uma nova instância. Exemplo fictício: `Documento.withComprovantes`.

Regras também podem ficar no próprio domínio, por exemplo métodos como `ativo()` ou `acessoPermitido()` em um objeto de domínio.

### Dependências entre camadas

Padrão recomendado para módulos que adotam a organização hexagonal: o serviço de aplicação recebe e devolve tipos do domínio e depende de ports.

Desvios observados, que servem de ponto de revisão:

- serviço de aplicação que importa e devolve DTO HTTP;
- serviço de aplicação que importa classe localizada em `infra`;
- serviço de aplicação que recebe `MultipartFile`;
- serviço de aplicação que usa diretamente entidade e repositório JPA;
- serviço de aplicação que injeta implementação concreta e recebe `HttpServletRequest`.

### Operações com sistemas externos

As operações que combinam gravação local e efeito em sistema externo, incluindo compensação de criação de usuário ou cliente em provedor de identidade e compensação de fluxos de orquestração, estão descritas em [transações, concorrência e integrações](transacoes-concorrencia-e-integracoes.md).

## 4. Repositories e adapters

| Contexto | Forma |
| --- | --- |
| Camadas técnicas | Interface `*Repository` estende `JpaRepository` e, com filtros dinâmicos, `JpaSpecificationExecutor`. O service usa essa interface. |
| Hexagonal | Interface `*EntityRepository` do Spring Data é usada pelo `*RepositoryAdapter`, que implementa `*RepositoryPort` e converte entidades para o domínio. |

Os adapters podem usar `@Service`, `@Component` ou `@Repository`. Ao criar um adapter, use a anotação predominante entre os adapters do mesmo módulo.

## 5. Eventos e jobs

Em aplicações com Spring Modulith, serviços podem publicar eventos por uma port de publicação, e consumidores podem usar `@ApplicationModuleListener`. A auditoria pode registrar trilhas a partir desses eventos.

Jobs agendados usam `@Scheduled`. Eles podem ficar no módulo responsável pelo contexto ou em um módulo de processamento separado que chama a API por cliente HTTP.

A coordenação de jobs entre instâncias está descrita em [transações, concorrência e integrações](transacoes-concorrencia-e-integracoes.md#35-jobs-agendados).

## 6. Nomenclatura

| Elemento | Camadas técnicas | Hexagonal |
| --- | --- | --- |
| Controller | `<Recurso>Controller` | `<Recurso>Controller` |
| Service | `<Recurso>Service`, classe concreta | `<Recurso>Service`, interface; `<Recurso>ServiceImpl` |
| Entidade JPA | nome do conceito, como `Cadastro` | `<Conceito>Entity` |
| Repository Spring Data | `<Entidade>Repository` | `<Entidade>EntityRepository` |
| Specification | `<Entidade>Specification` | `<Entidade>EntitySpecification` |
| Mapper | `<Recurso>Mapper` | `<Recurso>Mapper` para persistência; `<Recurso>DTOMapper` para HTTP |
| Port e adapter | — | `<Recurso>RepositoryPort`, `<Recurso>RepositoryAdapter` |
| Tabela | prefixo `tb_` | prefixo `tb_` |

Abordagem a evitar: reproduzir grafias incorretas em nomes novos de pacotes, classes e arquivos. Em nomes já publicados como pacote ou contrato, preserve o nome existente enquanto a correção não fizer parte da solicitação.

Nomes de métodos podem combinar inglês e português, como `register`, `update`, `getById`, `ativarById` e `inativarById`. Siga os nomes usados pelo recurso equivalente.

## 7. Qualidade e manutenção

As orientações desta seção são padrões recomendados. Considere o contexto existente e evite refatorações que não sejam necessárias à tarefa ou à correção de um risco relevante.

### 7.1 Nomes

Padrão recomendado: escreva nomes novos de pacotes, classes e arquivos de acordo com a convenção do módulo e com a grafia correta.

Grafias divergentes podem aparecer em pacotes, classes, mensagens e propriedades de build. Nomes já publicados como pacote, classe usada por outros componentes ou contrato permanecem como estão enquanto a correção não fizer parte da solicitação. Renomear esses elementos pode afetar referências e configurações.

### 7.2 Imports e código comentado

Padrão recomendado: em código novo ou alterado, mantenha somente os imports utilizados e evite deixar trechos comentados dentro de fluxos ativos.

Pontos de revisão observados: entidades e DTOs com imports de persistência sem uso, e chamadas comentadas dentro de services ativos.

### 7.3 Código sem uso identificado

Padrão recomendado: antes de reutilizar ou ampliar DTOs, mappers e entidades existentes, confirme que participam de algum fluxo.

Mappers sem métodos de conversão, DTOs usados apenas em sua própria declaração e entidades sem repository ou uso em services indicam código remanescente.

### 7.4 Contratos duplicados

Padrão recomendado: quando o projeto compartilha contratos entre módulos, reutilize o contrato compartilhado. Quando o projeto mantém cópias, atualize todas as cópias afetadas pela mudança.

Um módulo de processamento pode repetir DTOs da API. Em monólitos modulares, contratos de eventos usados por outros módulos podem ficar em módulos próprios `*-events`.

### 7.5 Duplicação de regras de negócio

Padrão recomendado: mantenha cada regra de negócio em um único ponto responsável, no service ou no domínio adotado pelo módulo. Quando a mesma regra precisar valer no backend e no frontend, mantenha os limites equivalentes.

Regras repetidas em services diferentes tendem a divergir com o tempo. Antes de copiar uma regra, verifique se ela pode ser reutilizada pelo componente que já a implementa, respeitando as dependências permitidas entre módulos.

### 7.6 Métodos extensos e responsabilidades

Padrão recomendado: mantenha cada método dedicado a uma responsabilidade coerente com a camada em que está.

Services que acumulam orquestração, integração externa, montagem de mensagens e regras de negócio são um ponto de revisão. Extraia comportamento somente quando a extração reduzir a complexidade da alteração em curso ou quando o módulo já adotar essa separação. Evite criar camadas ou abstrações apenas para dividir código que permanece simples.

### 7.7 Acoplamento e abstrações

Padrão recomendado: respeite as dependências entre camadas e módulos definidas pelo projeto.

Evite acoplamento desnecessário, como serviço de aplicação que depende de DTO HTTP, de classe de infraestrutura ou de implementação concreta quando existe interface.

Evite abstrações prematuras ou excessivas. Introduza interfaces, ports ou camadas adicionais quando o projeto já as utiliza ou quando houver necessidade concreta de substituição, isolamento ou teste. Não aumente a complexidade de uma alteração com estruturas que o módulo não adota.

### 7.8 Desempenho

Padrão recomendado: evite consultas N+1. Quando uma lista precisa de dados relacionados, carregue esses dados por consulta agrupada ou por carregamento definido na consulta.

Avalie paginação em listagens novas que possam crescer, quando o contrato permitir. Considere o custo de filtros aplicados em memória depois da consulta.

### 7.9 Exposição de dados e contratos

Padrão recomendado: inclua na resposta somente os campos necessários ao consumidor. Mantenha credenciais, segredos e propriedades internas fora das respostas que não precisam deles.

Avalie o impacto de qualquer mudança sobre contratos HTTP existentes, incluindo caminhos, parâmetros, status e formato de resposta. Preserve o contrato, salvo quando sua alteração fizer parte da solicitação. Mudanças que quebrem contrato exigem confirmação.

### 7.10 Compatibilidade com versões e dependências

Padrão recomendado: use APIs e bibliotecas compatíveis com as versões de Java, Spring Boot e demais dependências declaradas no módulo.

Não adicione dependências nem atualize versões sem necessidade da tarefa. Quando módulos do mesmo build declararem versões diferentes de uma dependência, preserve a versão do módulo alterado, salvo se a solicitação incluir o alinhamento.

### 7.11 Concorrência e consistência

Padrão recomendado: verifique se a operação alterada pode ser executada concorrentemente e se suas gravações permanecem consistentes. As orientações estão em [transações, concorrência e integrações](transacoes-concorrencia-e-integracoes.md).

### 7.12 Documentação e implementação

Padrão recomendado: confira a documentação interna com o código antes de usá-la como descrição do comportamento atual, conforme a [precedência das orientações](../SKILL.md#precedência-das-orientações).

Divergências que podem ocorrer:

- documentação que cita diretórios ausentes da árvore atual;
- regra que descreve uma extração de módulos como pendente quando os módulos já existem;
- documentação que informa versão de biblioteca diferente da declarada no build;
- regra de testes que menciona tipos de teste ausentes do código.

### 7.13 Revisão da alteração

Antes de concluir, verifique no código alterado:

- dependências entre camadas coerentes com a organização do módulo;
- dados expostos na resposta limitados ao contrato;
- consistência das gravações da operação;
- consultas repetidas por item de uma lista;
- métodos e classes com responsabilidades acumuladas introduzidas pela alteração;
- impacto no contrato existente e compatibilidade com as versões do módulo;
- nomes, imports e ausência de trechos comentados introduzidos pela alteração.
