# Comparação das abordagens

Referência da Skill [java-springboot](../SKILL.md).

Esta comparação reúne alternativas técnicas de implementação em backends Java com Spring Boot. As colunas representam perfis de aplicação, identificados por sua organização. Use a comparação para reconhecer a convenção do módulo alterado e escolher a alternativa compatível com ela.

## 1. Perfis comparados

| Perfil | Organização |
| --- | --- |
| Camadas técnicas | Pacotes por camada técnica; processamento separado que pode chamar a API por cliente HTTP |
| Hexagonal modular | Módulos por contexto, organização hexagonal por subdomínio e Spring Modulith |
| Camadas com facade | Pacotes por camada técnica, com facade entre controller e service em parte dos recursos |
| Hexagonal com módulos por contexto | Módulos por contexto, organização hexagonal por subdomínio e Spring Modulith |

## 2. Comparação

| Tema | Camadas técnicas | Hexagonal modular | Camadas com facade | Hexagonal com módulos por contexto |
| --- | --- | --- | --- | --- |
| Java | 21 | 25 | 25 | 25 |
| Spring Boot | 3.4.x | 4.1.x | 4.0.x | 4.0.x |
| Organização | Pacotes por camada técnica | Módulos Maven por contexto, hexagonal por subdomínio, Modulith | Pacotes por camada técnica, com facade | Módulos Maven por contexto, hexagonal por subdomínio, Modulith |
| Service | Classe concreta `*Service` | Interface `*Service` e `*ServiceImpl` | Classe concreta `*Service` | Interface `*Service` e `*ServiceImpl` |
| Acesso a dados | `*Repository` Spring Data usado pelo service | Ports e adapters; JPA e JDBC | `*Repository` JPA e repositórios JDBC | `*RepositoryPort` e `*RepositoryAdapter` sobre `*EntityRepository` |
| Entidade | Nome do conceito | Sufixo `Entity` | Nome do conceito | Sufixo `Entity` |
| DTO | `Request`, `Update`, `SearchRequest`, `Response`; classes Lombok | Records de resposta de consulta | `RegisterRequest`, `UpdateRequest`, `SearchRequest`, `Response`, `ListResponse`; classes Lombok | `DTO`, `SearchDTO`, `RegisterDTO`, `UpdateDTO`; classes Lombok e records |
| Mapeamento | ModelMapper estrito; manual em recursos posteriores | MapStruct; `*Mapper` e `*DTOMapper` | MapStruct entre entidade e DTO | MapStruct; `*Mapper` e `*DTOMapper` |
| Validação | Imperativa nos services | Códigos de retorno de negócio nas consultas | SentinelFlow no DTO, executado na facade | SentinelFlow em `*Validator`; Bean Validation pontual |
| Specifications | Metamodelo | Metamodelo | Nomes textuais | Metamodelo, com uso pontual de nomes textuais |
| Migrations | Liquibase com SQL e rollback | Sem Liquibase; esquema sob responsabilidade de outra aplicação | Liquibase, um master por banco | Liquibase, migrations por módulo e master no módulo de composição |
| Identificador | UUID gerado pela aplicação; `Long` em tabelas de referência | Inteiros, sequências e UUID conforme a tabela | UUID e sequências conforme a tabela | UUID v7 gerado pelo banco; `Long` em tabelas de referência |
| Autenticação | JWT do Keycloak | Credenciais de cliente, JWT interno e certificado | JWT do Keycloak | JWT do Keycloak |
| Autorização | `@PreAuthorize` por autoridade na maioria dos endpoints | Regras de acesso do cliente: ativo, IP e operação | `@PreAuthorize` em parte dos controllers | `@PreAuthorize` na maioria dos controllers, com verificação de vínculo |
| Erros | Handler central; 404, 400, 403 e 500 | Handler central com 409; consultas usam código no corpo com HTTP 200 | Handler central; 404, 400, 403 e 500 | Handler central com 409 |
| Testes | Cobertura reduzida | Testes unitários numerosos | Sem testes identificados | Testes unitários numerosos e verificação Modulith |
| `open-in-view` | `true` | `false` | — | `true` |

Outras organizações observadas:

| Aplicação | Organização |
| --- | --- |
| Processamento em lote | Spring Batch, por job e etapa |
| Aplicação legada | Java 8, controller de consultas que injeta vários serviços |
| Conector | Controller e service |

## 3. Padrões comuns

- Controllers `@RestController` com injeção por construtor.
- Respostas HTTP por DTOs.
- Spring Data JPA com PostgreSQL.
- Specifications para filtros dinâmicos.
- Tratamento centralizado de exceções com `@ControllerAdvice`, corpo com `message` e `timestamp` e erros por campo em falhas de validação.
- Tabelas com prefixo `tb_`.
- Inativação lógica por status em cadastros.

Esses padrões são recorrentes. Em um projeto com outra convenção estabelecida, prevalece a convenção desse projeto.

Conceitos gerais, como validação no servidor e contrato uniforme de erros, também se aplicam a backends em outras plataformas. As implementações específicas dessas plataformas pertencem às Skills correspondentes.

## 4. Decisões vinculadas ao contexto

As decisões abaixo são alternativas válidas quando o contexto indicado se repetir:

- Envelope de consulta com `uid`, `codigo` e `mensagem` e falhas de negócio com HTTP 200, para compatibilidade com contrato anterior.
- Caminhos `all` e `byId?id=`, para compatibilidade com contrato anterior.
- Prefixo `/api/v{version}` aplicado por configuração.
- Schema PostgreSQL por contexto e referências entre contextos por identificador.
- Enums persistidos como código de um caractere com `spring-mapper-enum`.
- Várias fontes PostgreSQL na mesma aplicação.
- Processamento separado que consome a API por cliente HTTP.
- Eventos em módulos próprios consumidos pela auditoria.

## 5. Abordagens a evitar

| Comportamento | Motivo |
| --- | --- |
| Endpoints de anexos sem autorização específica | A operação fica sujeita apenas à autenticação geral. |
| Escopo por titular definido pelo filtro enviado pelo cliente | O cliente pode influenciar o conjunto de dados acessado. |
| Autoria recebida no corpo da requisição | O autor deixa de ser obtido do usuário autenticado. |
| Número de negócio calculado por contagem | Criações concorrentes podem gerar o mesmo número. |
| Enriquecimento de lista com consulta por item | O número de consultas cresce com o tamanho da lista. |
| Exceções de arquivo fora do contrato de erros | Situações previstas podem resultar em HTTP 500. |
| Senha de integração na resposta de detalhe | A credencial fica exposta a quem consulta o detalhe. |
| Rotas internas que exigem somente autenticação | Falta verificação da autoridade da operação. |
| Endpoints públicos com dados cadastrais | Dados pessoais ficam acessíveis sem autenticação. |
| Respostas em `Map<String, Object>` | O contrato deixa de ter estrutura declarada, salvo exigência de compatibilidade. |
| Dependência da aplicação para infraestrutura | A camada de aplicação passa a conhecer detalhes de persistência, DTOs ou HTTP. |
| Alteração de recurso sem verificação de vínculo | O acesso ao recurso de um titular não segue a verificação das demais operações. |
| Consulta de chave de integração autorizada por leitura | A credencial pode ser obtida sem autoridade de administração. |
| Compensação dentro da transação que capturou a falha | A compensação pode ser desfeita com a transação marcada para rollback. |
| Jobs sem coordenação entre instâncias | Mais de uma instância pode executar o mesmo agendamento. |
| Specifications com atributos textuais | Mudanças de atributo deixam de ser verificadas na compilação. |
| Credenciais em arquivos versionados | Segredos ficam disponíveis a quem acessa o repositório. |
| Listagens sem paginação | O volume devolvido cresce sem limite quando os dados aumentam; preserve o contrato existente quando ele exigir coleção completa. |
| Grafias divergentes em nomes estruturais | Nomes incorretos dificultam busca e padronização em código novo. |

Esses comportamentos precisam de avaliação antes de serem reutilizados. A correção de um comportamento existente deve respeitar a precedência das orientações e o contrato do recurso.
