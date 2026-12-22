# Catálogo de Skills

Organize as Skills por domínio. Cada Skill deve ficar em uma pasta própria contendo `SKILL.md`, dentro da categoria correspondente.

Categorias:

- `frontend/`
- `backend/`
- `database/`
- `architecture/`
- `engineering/`
- `boilerplate/`: concepção, estruturação e inicialização de projetos.

Exemplo: `.agents/skills/backend/java-springboot/SKILL.md`.

## Skills disponíveis

| Skill | Localização | Finalidade |
| --- | --- | --- |
| [java-springboot](backend/java-springboot/SKILL.md) | `backend/java-springboot/` | Análise, implementação, manutenção e testes de backends com Java e Spring Boot. |
| [software-project-creation](boilerplate/software-project-creation/SKILL.md) | `boilerplate/software-project-creation/` | Concepção, planejamento, arquitetura, estruturação e inicialização de novos projetos de software, com visão global e independente de tecnologia. |
| [react-typescript](frontend/react-typescript/SKILL.md) | `frontend/react-typescript/` | Análise, implementação, manutenção e testes de interfaces web com React e TypeScript. |
| [react-native-expo](frontend/react-native-expo/SKILL.md) | `frontend/react-native-expo/` | Análise, implementação, manutenção e testes de aplicações mobile com React Native, Expo e TypeScript. |
| [react-hook-form-zod](frontend/react-hook-form-zod/SKILL.md) | `frontend/react-hook-form-zod/` | Implementação, manutenção e testes de formulários com React Hook Form e validação com Zod. |

## Estruturas criadas, com conteúdo pendente

As Skills abaixo têm a pasta e o arquivo `SKILL.md` criados a partir do [template de Skill](comum/skill-template.md). O conteúdo técnico ainda não foi elaborado, e elas não devem ser usadas como orientação enquanto estiverem pendentes.

| Skill | Localização | Categoria |
| --- | --- | --- |
| [tanstack-query](frontend/tanstack-query/SKILL.md) | `frontend/tanstack-query/` | Frontend |
| [tailwind-css](frontend/tailwind-css/SKILL.md) | `frontend/tailwind-css/` | Frontend |
| [nodejs-typescript](backend/nodejs-typescript/SKILL.md) | `backend/nodejs-typescript/` | Backend |
| [spring-security-keycloak](backend/spring-security-keycloak/SKILL.md) | `backend/spring-security-keycloak/` | Backend |
| [rest-api-design](backend/rest-api-design/SKILL.md) | `backend/rest-api-design/` | Backend |
| [postgresql](database/postgresql/SKILL.md) | `database/postgresql/` | Database |
| [liquibase](database/liquibase/SKILL.md) | `database/liquibase/` | Database |
| [database-modeling](database/database-modeling/SKILL.md) | `database/database-modeling/` | Database |
| [database-performance](database/database-performance/SKILL.md) | `database/database-performance/` | Database |
| [clean-architecture](architecture/clean-architecture/SKILL.md) | `architecture/clean-architecture/` | Architecture |
| [software-design](architecture/software-design/SKILL.md) | `architecture/software-design/` | Architecture |
| [software-architecture](architecture/software-architecture/SKILL.md) | `architecture/software-architecture/` | Architecture |
| [code-review](engineering/code-review/SKILL.md) | `engineering/code-review/` | Engineering |
| [testing](engineering/testing/SKILL.md) | `engineering/testing/` | Engineering |
| [technical-documentation](engineering/technical-documentation/SKILL.md) | `engineering/technical-documentation/` | Engineering |
| [git-workflow](engineering/git-workflow/SKILL.md) | `engineering/git-workflow/` | Engineering |

Todas as Skills seguem a [política de confidencialidade, anonimização e proteção das fontes](comum/confidencialidade.md), os [padrões da biblioteca](comum/standards.md) e o [template de Skill](comum/skill-template.md).

## Documentação compartilhada

A pasta `comum/` contém a documentação usada pelas Skills:

- [Política de confidencialidade, anonimização e proteção das fontes](comum/confidencialidade.md)
- [Padrões da biblioteca](comum/standards.md)
- [Template de Skill](comum/skill-template.md)

Essa pasta faz parte da instalação. Ao copiar ou vincular as Skills, inclua `comum/` e este catálogo, para que os links relativos continuem válidos.

## Instalação

A estratégia principal é instalar as Skills reutilizáveis no diretório do usuário, em `~/.agents/skills/`. Também é possível instalá-las localmente em `.agents/skills/` de um projeto.

Ao instalar, copie ou vincule o conteúdo completo de `.agents/skills/`: todas as categorias, `comum/` e este catálogo. Os links entre as Skills, o catálogo e a documentação compartilhada são relativos a essa estrutura.
