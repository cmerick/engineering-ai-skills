# Engineering AI Skills — Project Roadmap

## 1. Contexto do projeto

Estamos desenvolvendo uma biblioteca centralizada de Skills para agentes de Inteligência Artificial, priorizando inicialmente o Cursor.

O objetivo é criar um repositório versionado de conhecimentos, padrões, procedimentos e boas práticas de engenharia de software, permitindo que agentes de IA executem tarefas seguindo padrões técnicos consistentes.

O projeto deverá utilizar o padrão aberto Agent Skills, mantendo compatibilidade futura com Codex, Claude Code e outros agentes compatíveis.

O idioma padrão da documentação será português brasileiro.

## 2. Regras de execução

- Trabalhe incrementalmente, respeitando a ordem das etapas.
- Não crie todas as Skills de uma única vez.
- Antes de implementar qualquer Skill, analise sua finalidade e identifique possíveis sobreposições.
- Priorize conteúdo técnico, específico e acionável.
- Diferencie regras obrigatórias de recomendações.
- Não invente padrões técnicos que não tenham sido definidos.
- Quando houver decisões técnicas pendentes, registre-as e solicite confirmação.
- Preserve os padrões já existentes no repositório.
- Atualize o README quando houver mudanças relevantes.
- Não considere uma etapa concluída sem revisar os arquivos criados.
- Não adicione dependências desnecessárias.
- Não execute comandos destrutivos sem autorização.
- Siga a [política de confidencialidade, anonimização e proteção das fontes](.agents/skills/comum/confidencialidade.md) ao criar ou revisar Skills, documentação e relatórios de análise.
- Não modifique os projetos consultados como referência.

## 3. Estrutura planejada

Organize as Skills nas seguintes categorias:

### Frontend
- react-typescript
- react-native-expo
- react-hook-form-zod
- tanstack-query
- tailwind-css

### Backend
- java-springboot
- nodejs-typescript
- spring-security-keycloak
- rest-api-design

### Database
- postgresql
- liquibase
- database-modeling
- database-performance

### Architecture
- clean-architecture
- software-design
- software-architecture

### Engineering
- code-review
- testing
- technical-documentation
- git-workflow

### Boilerplate
- software-project-creation

Não crie todas essas Skills imediatamente. Elas representam o escopo planejado.

## 4. Etapas de desenvolvimento

### Etapa 1 — Fundação

- Revisar a estrutura atual do repositório.
- Validar a compatibilidade com o formato Agent Skills.
- Revisar README.md.
- Revisar CONTRIBUTING.md.
- Revisar os padrões da biblioteca.
- Revisar o template de Skill.
- Estabelecer critérios de qualidade para criação e manutenção das Skills.
- Documentar como utilizar as Skills no Cursor.

Critério de conclusão: estrutura consistente, documentação organizada e processo de criação definido.

### Etapa 2 — Skill Java/Spring Boot

Esta será a primeira Skill completa do projeto.

Tecnologias e conhecimentos:

- Java 21.
- Spring Boot.
- Spring Data JPA.
- PostgreSQL.
- Liquibase.
- Lombok.
- Spring Security.
- Keycloak.
- Bean Validation.
- REST APIs.
- Testes unitários e de integração.

Organize o conhecimento em:

1. Estrutura e arquitetura.
2. Convenções de desenvolvimento.
3. Entidades e persistência.
4. DTOs e mapeamento.
5. Services e regras de negócio.
6. Controllers e APIs REST.
7. Consultas e Specifications.
8. Validações.
9. Tratamento de exceções.
10. Segurança e autenticação.
11. Migrations.
12. Testes.

Utilize referências complementares quando o conteúdo ficar extenso.

### Etapa 3 — Estrutura das Skills planejadas

- Criar somente a estrutura de pastas e o arquivo `SKILL.md` das Skills previstas na estrutura planejada que ainda não existem.
- Usar o template de Skill e manter a compatibilidade com o formato Agent Skills.
- Não elaborar o conteúdo técnico dessas Skills nesta etapa.
- Identificar no catálogo as estruturas cujo conteúdo permanece pendente.

Critério de conclusão: todas as Skills previstas possuem pasta e `SKILL.md`, e o catálogo distingue as Skills elaboradas das estruturas pendentes.

### Etapa 4 — Elaboração das Skills pendentes

- Revisar e elaborar o conteúdo das Skills cuja estrutura foi criada na Etapa 3.
- Seguir a documentação da biblioteca, incluindo padrões, template, política de confidencialidade e critérios de qualidade.
- Seguir a ordem das Skills na estrutura planejada.
- Executar uma subetapa por vez e solicitar aprovação antes de implementar a Skill seguinte.
- Atualizar o catálogo quando uma Skill passar a ter conteúdo elaborado.

| Subetapa | Skill | Situação |
| --- | --- | --- |
| 4.1 | `react-typescript` | Aprovada |
| 4.2 | `react-native-expo` | Aprovada |
| 4.3 | `react-hook-form-zod` | Aprovada |
| 4.4 | `tanstack-query` | Pendente |
| 4.5 | `tailwind-css` | Pendente |
| 4.6 | `nodejs-typescript` | Pendente |
| 4.7 | `spring-security-keycloak` | Pendente |
| 4.8 | `rest-api-design` | Pendente |
| 4.9 | `postgresql` | Pendente |
| 4.10 | `liquibase` | Pendente |
| 4.11 | `database-modeling` | Pendente |
| 4.12 | `database-performance` | Pendente |
| 4.13 | `clean-architecture` | Pendente |
| 4.14 | `software-design` | Pendente |
| 4.15 | `software-architecture` | Pendente |
| 4.16 | `code-review` | Pendente |
| 4.17 | `testing` | Pendente |
| 4.18 | `technical-documentation` | Pendente |
| 4.19 | `git-workflow` | Pendente |

Critério de conclusão: as 19 Skills têm conteúdo técnico elaborado e revisado pelos critérios de qualidade, e o catálogo as apresenta como disponíveis.