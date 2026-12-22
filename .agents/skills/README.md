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
| [tanstack-query](frontend/tanstack-query/SKILL.md) | `frontend/tanstack-query/` | Implementação, manutenção e testes de estado remoto com TanStack Query, incluindo consultas, cache e mutações. |
| [tailwind-css](frontend/tailwind-css/SKILL.md) | `frontend/tailwind-css/` | Implementação, manutenção e revisão de estilos com Tailwind CSS. |
| [nodejs-typescript](backend/nodejs-typescript/SKILL.md) | `backend/nodejs-typescript/` | Análise, implementação, manutenção e testes de backends com Node.js e TypeScript. |
| [spring-security-keycloak](backend/spring-security-keycloak/SKILL.md) | `backend/spring-security-keycloak/` | Configuração, implementação, manutenção e testes de autenticação e autorização com Spring Security e Keycloak. |
| [rest-api-design](backend/rest-api-design/SKILL.md) | `backend/rest-api-design/` | Desenho, evolução, documentação e revisão de contratos de APIs REST. |
| [postgresql](database/postgresql/SKILL.md) | `database/postgresql/` | Implementação, manutenção e revisão de estruturas e consultas em bancos PostgreSQL. |
| [liquibase](database/liquibase/SKILL.md) | `database/liquibase/` | Criação, manutenção e revisão de migrations de banco de dados com Liquibase. |
| [database-modeling](database/database-modeling/SKILL.md) | `database/database-modeling/` | Modelagem de dados e revisão de modelos de bancos relacionais. |
| [database-performance](database/database-performance/SKILL.md) | `database/database-performance/` | Análise, melhoria e revisão do desempenho de consultas e operações em bancos de dados. |
| [clean-architecture](architecture/clean-architecture/SKILL.md) | `architecture/clean-architecture/` | Implementação, manutenção e revisão de código organizado segundo Clean Architecture e arquitetura hexagonal. |
| [software-design](architecture/software-design/SKILL.md) | `architecture/software-design/` | Design, refatoração e revisão de classes, funções, módulos e interfaces internas. |
| [software-architecture](architecture/software-architecture/SKILL.md) | `architecture/software-architecture/` | Decisões, evolução, documentação e revisão da arquitetura de sistemas, módulos, contextos e comunicação entre eles. |
| [code-review](engineering/code-review/SKILL.md) | `engineering/code-review/` | Revisão de alterações de código, configuração, migrations, testes e documentação, com achados classificados por severidade. |
| [testing](engineering/testing/SKILL.md) | `engineering/testing/` | Estratégia, criação, manutenção, execução e revisão de testes automatizados. |
| [technical-documentation](engineering/technical-documentation/SKILL.md) | `engineering/technical-documentation/` | Criação, atualização, organização e revisão de documentação técnica. |
| [git-workflow](engineering/git-workflow/SKILL.md) | `engineering/git-workflow/` | Fluxo de trabalho com Git: branches, commits, sincronização com o remoto, pull requests e conflitos. |

## Estruturas criadas, com conteúdo pendente

Nenhuma Skill está pendente. Todas as Skills previstas têm conteúdo técnico elaborado e estão listadas em [Skills disponíveis](#skills-disponíveis).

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
