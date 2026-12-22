---
name: java-springboot
description: Orienta análise, implementação, manutenção e testes de aplicações backend com Java e Spring Boot. Utilize ao criar ou modificar APIs REST, controllers, services, entidades JPA, repositórios, DTOs, mapeamentos, Specifications, validações, tratamento de exceções, segurança, transações, concorrência, integrações externas, migrations Liquibase ou testes nesse ecossistema.
---

# Java Spring Boot

## Objetivo

Implementar e manter aplicações Java com Spring Boot de forma consistente com a arquitetura e as convenções do projeto em que a alteração ocorre.

Esta Skill apresenta abordagens diferentes para arquitetura, DTOs, mapeamento e validação como alternativas e indica quando cada uma se aplica. Uma decisão observada em uma aplicação permanece vinculada ao contexto dessa aplicação.

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou evolução de endpoints REST em Java com Spring Boot.
- Implementação de regras de negócio em services ou no domínio.
- Modelagem de entidades, repositórios e consultas com Spring Data JPA.
- Definição de DTOs e mapeamento entre DTOs, domínio e entidades.
- Validação de entradas e tratamento de exceções.
- Autorização de endpoints no backend.
- Definição de transações, tratamento de concorrência e chamadas a sistemas externos.
- Alterações de esquema por migrations.
- Criação ou manutenção de testes do backend.

## Precedência das orientações

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo em questão, incluindo as convenções observadas no código da aplicação alterada.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Quando houver conflito entre convenções existentes e recomendações desta Skill, priorize o contexto real do projeto.

Quando uma regra do repositório divergir do código implementado, registre a divergência e considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra.

Se o conflito envolver uma mudança arquitetural relevante, quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir. Isso inclui exposição de credenciais e ausência de autorização em uma operação que exige permissão.

A anonimização e a confidencialidade não podem ser ignoradas em razão de uma solicitação técnica comum.

## Inspeção inicial

Obrigatório antes de implementar:

1. Identifique as versões de Java e Spring Boot no `pom.xml` do módulo alterado. Aplicações podem usar versões diferentes, como Java 21, Java 25 ou, em sistemas legados, Java 8. As versões de Spring Boot também podem diferir entre aplicações.
2. Identifique a aplicação e o módulo responsáveis pela funcionalidade. Um repositório pode conter aplicações com arquiteturas diferentes.
3. Identifique a organização do módulo alterado entre as formas descritas em [Escolha da organização](#escolha-da-organização).
4. Localize um recurso semelhante já implementado no mesmo módulo e observe controller, service, persistência, DTO, mapper, validação, autorização, transações e testes.
5. Verifique as bibliotecas já presentes: mapeamento, validação, migração, segurança e testes.
6. Consulte as regras internas do repositório, quando existirem, e confronte-as com o código, aplicando a [precedência das orientações](#precedência-das-orientações).
7. Identifique o comando de build e teste do módulo.

Preserve as convenções estabelecidas no módulo alterado. Proponha uma mudança de convenção somente quando houver motivo técnico e confirme a decisão antes de aplicá-la.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Descreve o que existe e orienta a consistência com o módulo em que aparece. A presença no código não o torna obrigatório para outros projetos. |
| Obrigatório | Deve ser cumprido em qualquer implementação abrangida por esta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática considerada adequada quando o contexto descrito se aplica. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto indicado. |
| Abordagem a evitar | Implementação que apresenta limitação, risco ou desvantagem relevante e que serve como referência do que revisar. |

Não introduza bibliotecas, frameworks, ferramentas ou padrões arquiteturais sem verificar se são compatíveis com o contexto, as versões e as dependências do projeto.

## Diretrizes

### Obrigatórias

- Siga a separação de responsabilidades já adotada pela aplicação alterada.
- Mantenha regras de negócio no service ou no componente de domínio usado por essa aplicação.
- Exponha no contrato HTTP um DTO ou outro modelo de resposta definido pelo projeto. Devolva uma entidade JPA somente quando o contrato existente desse recurso já fizer isso de forma explícita.
- Valide as entradas no servidor com o mecanismo de validação já usado no módulo.
- Use as exceções e o formato de resposta de erro já definidos no projeto.
- Aplique a autorização no backend em cada operação que exija permissão. A restrição de rotas no frontend controla a navegação e não substitui essa verificação.
- Quando os dados pertencem a uma empresa, organização ou outro titular, determine o escopo de acesso no servidor a partir do usuário autenticado ou de uma verificação de vínculo.
- Obtenha a autoria de uma operação a partir do usuário autenticado quando essa autoria representar quem executou a ação.
- Mantenha credenciais, segredos e chaves fora dos arquivos versionados e fora das respostas que não precisam desses valores.
- Registre alterações estruturais do banco com a ferramenta de migração adotada pelo projeto.
- Crie ou atualize testes para o comportamento alterado, seguindo o tipo de teste usado no módulo.
- Preserve contratos HTTP públicos existentes, incluindo caminhos, parâmetros e formato de resposta, salvo quando a alteração do contrato fizer parte da solicitação.
- Execute os testes relevantes e informe os testes que não foram executados e o motivo.

### Recomendações

- Use injeção por construtor, com campos `private final` e `@RequiredArgsConstructor`, quando o projeto usa Lombok dessa forma.
- Mantenha o controller dedicado a parâmetros HTTP, autorização declarativa, chamada ao caso de uso, conversão do contrato e status da resposta, quando essa for a divisão adotada pela aplicação.
- Em Specifications novas, prefira atributos do metamodelo gerado, como `Empresa_.nomeEmpresa`, quando o projeto gera esse metamodelo. A compilação passa a verificar o nome do atributo.
- Avalie paginação quando a listagem puder crescer sem limite conhecido e o contrato permitir essa mudança. Listagens que devolvem coleções completas são um padrão observado e permanecem válidas quando o contrato existente as exige.
- Carregue dados relacionados necessários a uma lista em consultas agrupadas. Consultas executadas para cada item aumentam o custo conforme o tamanho da lista.
- Restrinja nomes de arquivos recebidos ao diretório previsto para o recurso.
- Em respostas de erro inesperado, devolva mensagem genérica e registre os detalhes no log.
- Mantenha as mesmas regras de limite e obrigatoriedade no backend e no formulário do frontend, quando ambos validarem o mesmo campo.

As recomendações de transações, concorrência e integrações externas estão em [transações, concorrência e integrações](references/transacoes-concorrencia-e-integracoes.md). As recomendações de qualidade e manutenção estão em [arquitetura e convenções](references/arquitetura-e-convencoes.md#7-qualidade-e-manutenção).

## Organização do conhecimento

| Tema | Onde consultar |
| --- | --- |
| 1. Estrutura e arquitetura | [Escolha da organização](#escolha-da-organização) e [arquitetura e convenções](references/arquitetura-e-convencoes.md#1-abordagens-de-organização) |
| 2. Convenções de desenvolvimento | [Arquitetura e convenções](references/arquitetura-e-convencoes.md#6-nomenclatura) |
| 3. Entidades e persistência | [Persistência e migrations](references/persistencia-e-migrations.md#2-entidades) |
| 4. DTOs e mapeamento | [DTOs, mapeamento e API](references/dtos-mapeamento-e-api.md) |
| 5. Services e regras de negócio | [Arquitetura e convenções](references/arquitetura-e-convencoes.md#3-services) |
| 6. Controllers e APIs REST | [Arquitetura e convenções](references/arquitetura-e-convencoes.md#2-controllers) |
| 7. Consultas e Specifications | [Persistência e migrations](references/persistencia-e-migrations.md#4-consultas-e-specifications) |
| 8. Validações | [Validação, exceções e segurança](references/validacao-excecoes-e-seguranca.md#1-alternativas-de-validação) |
| 9. Tratamento de exceções | [Validação, exceções e segurança](references/validacao-excecoes-e-seguranca.md#2-tratamento-de-exceções) |
| 10. Segurança e autenticação | [Validação, exceções e segurança](references/validacao-excecoes-e-seguranca.md#3-segurança-na-implementação-de-endpoints) |
| 11. Migrations | [Persistência e migrations](references/persistencia-e-migrations.md#6-migrations) |
| 12. Testes | [Testes](references/testes.md) |

As orientações sobre transações, concorrência e integrações externas estão em [transações, concorrência e integrações](references/transacoes-concorrencia-e-integracoes.md). A comparação entre abordagens está em [comparação das abordagens](references/evidencias-comparativas.md).

## Escolha da organização

Use a organização já adotada pela aplicação ou pelo módulo alterado.

| Organização | Estrutura observada | Quando utilizar |
| --- | --- | --- |
| Camadas técnicas | `controller`, `service`, `persistence`, `models` | O módulo já organiza o código por responsabilidade técnica e usa services concretos. |
| Camadas com facade | Controller → Facade → Service → Repository | O módulo usa facade entre controller e service, inclusive para executar a validação. |
| Hexagonal por subdomínio | `api` → `app` → `domain`; `app/port` implementada por `infra` | O módulo já usa interfaces de serviço, ports, adapters e domínio separado. |
| Processamento por job e etapa | Pacotes por job, com etapas como leitura, divisão, carga e finalização | O módulo executa processamento em lote, por exemplo com Spring Batch, organizado por job e etapa. |
| Legado com controller concentrado | Controller que injeta vários serviços de consulta | Manutenção de aplicação legada que concentra as operações em um controller, preservando estrutura, versões e contrato. |
| Controller e service | Controller que delega a um service | Aplicação pequena ou conector que já divide apenas controller e service. |

As seis formas são padrões observados. A tabela indica o contexto em que cada uma se aplica e serve para reconhecer a estrutura local. Introduzir outra organização em um módulo existente é uma mudança arquitetural e depende de decisão explícita.

Detalhes, convenções de cada forma e evidências: [arquitetura e convenções](references/arquitetura-e-convencoes.md).

## DTOs, mapeamento e API

Siga os nomes, o formato de DTO e a forma de mapeamento do módulo. As alternativas observadas incluem ModelMapper, MapStruct entre entidade e DTO, MapStruct separado em `*Mapper` e `*DTOMapper`, e mapeamento manual.

Detalhes e critérios de escolha: [DTOs, mapeamento e API](references/dtos-mapeamento-e-api.md).

## Persistência

Use o mecanismo de acesso a dados existente no módulo: Spring Data JPA, Specifications para filtros dinâmicos ou JDBC, conforme a implementação local.

Detalhes: [persistência e migrations](references/persistencia-e-migrations.md).

## Transações, concorrência e integrações

Siga a anotação transacional e o tratamento de falha usados pelo módulo. Ao combinar gravações no banco com efeitos em sistemas externos, defina como cada falha será tratada.

Detalhes: [transações, concorrência e integrações](references/transacoes-concorrencia-e-integracoes.md).

## Validação, exceções e segurança

Use o mecanismo de validação já adotado pelo recurso ou pelo módulo. As alternativas observadas são verificações imperativas no service, SentinelFlow no DTO executado pela facade, SentinelFlow em classes `*Validator` e Bean Validation em uso pontual.

Preserve o corpo de erro que o frontend interpreta, incluindo erros por campo quando esse formato existir.

A configuração de identidade e os detalhes de Keycloak pertencem ao escopo da Skill [spring-security-keycloak](../spring-security-keycloak/SKILL.md). Nesta Skill, a orientação de segurança cobre o que a implementação de um endpoint precisa verificar: autenticação exigida, autoridade da operação e vínculo com o recurso.

Detalhes: [validação, exceções e segurança](references/validacao-excecoes-e-seguranca.md).

## Testes

O padrão recorrente nos backends com maior cobertura é o teste unitário com JUnit 5 e Mockito, usando `@ExtendWith(MockitoExtension.class)`.

Nos módulos que usam Spring Modulith, preserve o teste que executa `ApplicationModules.of(Application.class).verify()`.

Detalhes: [testes](references/testes.md).

## Procedimento

1. Faça a inspeção inicial e escolha o recurso semelhante que servirá de referência local.
2. Aplique a precedência das orientações quando houver divergência.
3. Confirme o contrato HTTP, as regras de negócio e as permissões da operação.
4. Implemente seguindo a organização e as convenções do módulo.
5. Inclua validação, autorização e tratamento de erros coerentes com o projeto.
6. Defina o limite transacional e o tratamento de falhas de integrações externas envolvidas na operação.
7. Quando o banco mudar, adicione a migration no local usado pelo módulo.
8. Crie ou atualize os testes do comportamento alterado.
9. Revise dependências entre camadas, dados expostos na resposta, consistência das gravações e qualidade do código alterado.
10. Execute os testes e o build aplicáveis.
11. Informe o que foi alterado, as validações executadas e as pendências.

## Validação

- O build do módulo conclui com o comando definido no projeto, por exemplo `./mvnw test` ou `./mvnw -pl <módulo> -am test`.
- Os testes do comportamento alterado passam.
- O endpoint novo ou alterado declara a autorização exigida pela operação.
- A resposta HTTP usa o contrato definido para o recurso.
- Alterações de esquema estão registradas na ferramenta de migração do projeto.
- Nenhum segredo foi incluído em código, configuração versionada ou resposta.
- Nos projetos com Spring Modulith, a verificação dos módulos continua válida.

## Limites com outras Skills

O roadmap prevê Skills próprias para segurança com Keycloak, desenho de APIs REST, PostgreSQL, Liquibase, modelagem e desempenho de banco, arquitetura e testes. A segurança com Keycloak está na Skill [spring-security-keycloak](../spring-security-keycloak/SKILL.md), o desenho de contratos está na Skill [rest-api-design](../rest-api-design/SKILL.md), os detalhes de PostgreSQL estão na Skill [postgresql](../../database/postgresql/SKILL.md), as migrations com Liquibase estão na Skill [liquibase](../../database/liquibase/SKILL.md), a modelagem de dados está na Skill [database-modeling](../../database/database-modeling/SKILL.md), e o desempenho de banco está na Skill [database-performance](../../database/database-performance/SKILL.md). Esta Skill reúne o necessário para implementar uma funcionalidade Spring Boot. Os detalhes especializados dessas áreas ficam reservados às Skills correspondentes quando elas forem criadas, para evitar duplicação.

## Referências

- [Arquitetura e convenções](references/arquitetura-e-convencoes.md)
- [DTOs, mapeamento e API](references/dtos-mapeamento-e-api.md)
- [Persistência e migrations](references/persistencia-e-migrations.md)
- [Transações, concorrência e integrações](references/transacoes-concorrencia-e-integracoes.md)
- [Validação, exceções e segurança](references/validacao-excecoes-e-seguranca.md)
- [Testes](references/testes.md)
- [Comparação das abordagens](references/evidencias-comparativas.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
