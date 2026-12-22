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
| 4.4 | `tanstack-query` | Aprovada |
| 4.5 | `tailwind-css` | Aprovada |
| 4.6 | `nodejs-typescript` | Aprovada |
| 4.7 | `spring-security-keycloak` | Aprovada |
| 4.8 | `rest-api-design` | Aprovada |
| 4.9 | `postgresql` | Aprovada |
| 4.10 | `liquibase` | Aprovada |
| 4.11 | `database-modeling` | Aprovada |
| 4.12 | `database-performance` | Aprovada |
| 4.13 | `clean-architecture` | Aprovada |
| 4.14 | `software-design` | Aprovada |
| 4.15 | `software-architecture` | Aprovada |
| 4.16 | `code-review` | Aprovada |
| 4.17 | `testing` | Aprovada |
| 4.18 | `technical-documentation` | Aprovada |
| 4.19 | `git-workflow` | Aprovada |

Critério de conclusão: as 19 Skills têm conteúdo técnico elaborado e revisado pelos critérios de qualidade, e o catálogo as apresenta como disponíveis.

Situação da Etapa 4: concluída. As 19 subetapas foram aprovadas, e o catálogo apresenta todas as Skills como disponíveis.

### Etapa 5 — Revisão, consistência e manutenção da biblioteca

- Revisar a consistência, a manutenção e a distribuição da biblioteca depois da elaboração das Skills previstas.
- Tratar os pontos identificados na revisão da biblioteca, que atribuiu nota 8,0 de 10 ao estado atual dos arquivos em disco.
- Conferir, no início de cada subetapa, se o problema correspondente ainda existe no estado atual dos arquivos.
- Executar uma subetapa por vez, apresentar o resultado e solicitar aprovação antes de iniciar a subetapa seguinte.
- Seguir a documentação da biblioteca, incluindo padrões, template, política de confidencialidade e critérios de qualidade.
- Preservar o conteúdo técnico útil, as alternativas técnicas e a distinção entre padrão observado, padrão recomendado, alternativa válida e abordagem a evitar.
- Registrar as decisões que dependem de confirmação e solicitar essa confirmação antes de aplicá-las.

Na verificação feita antes do planejamento desta etapa, os pontos identificados na revisão ainda estavam presentes nos arquivos. Nenhum deles foi registrado como já corrigido.

| Subetapa | Tema | Situação |
| --- | --- | --- |
| 5.1 | Consolidação do versionamento | Pendente |
| 5.2 | Atualização de referências e documentação | Pendente |
| 5.3 | Redução de repetição | Pendente |
| 5.4 | Validação automatizada | Pendente |
| 5.5 | Licença e instalação | Pendente |
| 5.6 | Revisão das convenções observadas | Pendente |
| 5.7 | Avaliação de novas áreas de cobertura | Pendente |

#### 5.1 — Consolidação do versionamento

Objetivo: revisar as alterações locais ainda não versionadas e preparar a conferência de que a versão commitada corresponde ao conteúdo elaborado da biblioteca.

Arquivos envolvidos:

- `PROJECT-ROADMAP.md`
- `.agents/skills/README.md`
- arquivos `SKILL.md` e arquivos de `references/` modificados no diretório de trabalho

Situação observada no planejamento:

- O histórico possui um único commit, `first commit`.
- Nesse commit, o catálogo marca 16 Skills como estruturas com conteúdo pendente.
- Nesse commit, o roadmap registra parte das subetapas da Etapa 4 como pendente.
- No diretório de trabalho, 26 arquivos estão modificados e ainda não foram commitados, incluindo a elaboração das Skills, a atualização do catálogo e a atualização do roadmap.
- Quem obtiver apenas a versão commitada recebe uma biblioteca menos completa do que a existente no diretório de trabalho.

Atividades:

- Listar as alterações locais com `git status` e revisar as diferenças com `git diff`, antes de qualquer commit.
- Conferir se as alterações locais correspondem à elaboração aprovada das Skills, ao catálogo atualizado e ao registro de conclusão da Etapa 4.
- Verificar se há arquivos não rastreados, arquivos ignorados ou conteúdo que não deva ser versionado, como segredos ou identificadores de fontes.
- Apresentar o resultado da revisão e informar quais arquivos entrariam em um commit.
- Criar o commit somente quando o usuário solicitar.
- Depois de um commit solicitado, conferir se a versão commitada contém todas as Skills elaboradas e o catálogo atualizado.
- Se subetapas posteriores aprovadas alterarem arquivos, repetir a conferência da versão commitada quando o usuário solicitar um novo commit.

Forma de conferência da versão commitada:

- Consultar `git status` e confirmar quais alterações permanecem fora do commit.
- Consultar o catálogo na versão commitada, com `git show HEAD:.agents/skills/README.md`, e verificar se todas as Skills previstas aparecem como disponíveis e se não há estruturas marcadas como conteúdo pendente.
- Comparar o conteúdo das Skills na versão commitada com o diretório de trabalho, com `git diff HEAD`, e verificar se o conteúdo técnico elaborado está presente no commit.
- Consultar o roadmap na versão commitada e verificar se o registro das etapas e das aprovações corresponde ao estado aprovado.
- Confirmar que a versão commitada não contém segredos nem informações que identifiquem fontes de referência.

Critério de conclusão: as alterações locais foram revisadas e o resultado foi apresentado ao usuário. O commit foi criado somente se o usuário o solicitou. Quando houver commit solicitado, a versão commitada contém as Skills elaboradas e o catálogo atualizado, ou as diferenças restantes foram informadas ao usuário.

Situação inicial: Pendente.

#### 5.2 — Atualização de referências e documentação

Objetivo: atualizar referências que ainda tratam Skills existentes como futuras ou pendentes e revisar documentos divergentes do estado atual da biblioteca.

Arquivos envolvidos:

- `.agents/skills/backend/java-springboot/SKILL.md`
- `.agents/skills/frontend/react-typescript/SKILL.md`
- `.agents/skills/frontend/react-native-expo/SKILL.md`
- `.agents/skills/backend/nodejs-typescript/SKILL.md`
- `.agents/skills/boilerplate/software-project-creation/SKILL.md`
- demais Skills que orientem a consulta ao catálogo para verificar quais Skills têm conteúdo elaborado
- `README.md`
- `.agents/skills/README.md`
- `docs/architecture-analysis.md`
- `AGENTS.md`, que aponta para `docs/architecture-analysis.md`
- `.agents/skills/backend/java-springboot/`, cujas referências podem repetir conteúdo desse documento

Situação observada no planejamento:

- Em `.agents/skills/backend/java-springboot/SKILL.md`, a seção "Limites com outras Skills" diz que os detalhes especializados ficam reservados às Skills correspondentes "quando elas forem criadas", embora essas Skills já estejam vinculadas no mesmo parágrafo.
- `.agents/skills/frontend/react-typescript/SKILL.md`, `.agents/skills/frontend/react-native-expo/SKILL.md` e `.agents/skills/backend/nodejs-typescript/SKILL.md` ainda orientam o que fazer "enquanto uma Skill especializada estiver pendente".
- `.agents/skills/boilerplate/software-project-creation/SKILL.md` afirma que Skills previstas no roadmap "podem ainda não existir".
- O `README.md` diz que as estruturas com conteúdo pendente estão identificadas no catálogo.
- O catálogo `.agents/skills/README.md` mantém o título "Estruturas criadas, com conteúdo pendente" para declarar que não há pendências.
- O `README.md` lista `prompt.md.example` na árvore da biblioteca, mas esse arquivo não existe e não aparece no histórico do repositório.
- `docs/architecture-analysis.md` fica fora de `.agents/skills/` e não acompanha a instalação das Skills.
- Parte de `docs/architecture-analysis.md` repete conteúdo das referências de Java e Spring Boot.
- A seção sobre integração com modelos de IA fica deslocada em relação ao restante da biblioteca.

Atividades:

- Atualizar as frases que ainda tratam Skills existentes como futuras ou pendentes.
- Avaliar as frases que orientam a consulta ao catálogo para verificar quais Skills têm conteúdo elaborado, mantendo a orientação de verificar a disponibilidade quando ela continuar útil para Skills futuras.
- Ajustar no `README.md` e no catálogo os textos e títulos sobre conteúdo pendente.
- Resolver a referência a `prompt.md.example`: remover a menção da árvore ou criar o arquivo, conforme a finalidade que ele deveria cumprir. A decisão está pendente de confirmação.
- Revisar `docs/architecture-analysis.md` quanto à sobreposição com as Skills, à seção sobre integração com modelos de IA e ao fato de o documento não acompanhar a instalação.
- Propor manter, consolidar ou mover o conteúdo de `docs/architecture-analysis.md`, sem apagar conhecimento técnico útil.
- Apresentar para confirmação qualquer mudança de localização que afete links.
- Se o `README.md` precisar apontar para a Etapa 5, atualizar essa referência durante a execução desta subetapa.
- Verificar os links relativos e as âncoras dos arquivos alterados.

Critério de conclusão: as frases que tratam Skills existentes como futuras ou pendentes foram atualizadas. Os textos e títulos do `README.md` e do catálogo sobre conteúdo pendente correspondem ao estado atual. A referência a `prompt.md.example` foi resolvida conforme a decisão confirmada, ou permanece registrada como pendente de confirmação. A proposta sobre `docs/architecture-analysis.md` foi apresentada, e mudanças de localização que afetem links foram aplicadas somente após confirmação. Os links dos arquivos alterados apontam para destinos existentes.

Situação inicial: Pendente.

#### 5.3 — Redução de repetição

Objetivo: avaliar e reduzir repetições entre Skills e documentos, preservando a compreensão de cada Skill carregada isoladamente e as orientações de segurança, confidencialidade e integridade dos dados.

Arquivos envolvidos:

- arquivos `SKILL.md` das Skills da biblioteca
- arquivos de `references/` das Skills
- `.agents/skills/comum/confidencialidade.md`
- `.agents/skills/comum/standards.md`
- `.agents/skills/comum/skill-template.md`
- `AGENTS.md`
- `docs/architecture-analysis.md`

Situação observada no planejamento:

- Quase todas as Skills repetem a seção de confidencialidade, a lista de precedência e a tabela de classificação das orientações.
- Cuidados técnicos reaparecem em várias Skills e em `docs/architecture-analysis.md`: autorização no backend, escopo por titular, segredos, consultas por item, preservação de contratos e testes do comportamento alterado.
- A política de confidencialidade inclui, nas seções sobre qualidade e manutenção de código e sobre transações e consistência, orientações que pertencem às Skills técnicas.
- A própria política de confidencialidade orienta que os demais documentos e as Skills apontem para ela, sem duplicar todo o conteúdo.

Atividades:

- Avaliar a repetição das seções de confidencialidade, precedência e classificação.
- Avaliar a repetição das recomendações técnicas entre Skills e documentos.
- Avaliar as orientações de qualidade e de transações presentes na política de confidencialidade e identificar as Skills técnicas às quais elas pertencem.
- Preservar a possibilidade de cada Skill ser compreendida e aplicada quando carregada isoladamente, mantendo em cada Skill a indicação necessária da política e das regras essenciais.
- Manter os links das Skills dentro de `.agents/skills/`, para continuarem válidos após a instalação.
- Preservar as orientações de segurança, confidencialidade e integridade dos dados ao reduzir duplicações.
- Fazer a redução de forma incremental e revisar cada alteração quanto a perda de conteúdo.
- Apresentar, antes de remover conteúdo repetido, quais trechos serão mantidos, quais serão substituídos por links e onde o conteúdo continuará disponível.
- Atualizar o template de Skill se a forma das seções compartilhadas mudar, para manter a consistência das próximas Skills.
- Verificar os links relativos e as âncoras depois das alterações.

Critério de conclusão: a repetição foi avaliada e a redução aprovada foi aplicada de forma incremental. Cada Skill continua compreensível e aplicável quando carregada isoladamente. As orientações de segurança, confidencialidade e integridade dos dados permanecem disponíveis. Os links das Skills permanecem dentro de `.agents/skills/`. A revisão confirmou que a redução não causou perda de conteúdo técnico útil.

Situação inicial: Pendente.

#### 5.4 — Validação automatizada

Objetivo: planejar e disponibilizar verificações automatizadas da estrutura, dos links, do catálogo e das regras de confidencialidade da biblioteca, com documentação de como executá-las.

Arquivos envolvidos:

- arquivos `SKILL.md` e arquivos de `references/` das Skills
- `.agents/skills/README.md`
- `.agents/skills/comum/`
- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `PROJECT-ROADMAP.md` e `docs/architecture-analysis.md`
- script de validação a ser criado, em local definido durante a execução
- documentação de contribuição ou de uso, para registrar como executar a validação

Situação observada no planejamento: não há script nem integração contínua para verificar frontmatter, links, âncoras, catálogo e regras de confidencialidade.

Atividades:

- Planejar verificações de:
  - presença e validade do frontmatter, incluindo `name` igual ao nome da pasta e limites da `description`;
  - unicidade dos nomes das Skills;
  - existência dos arquivos e âncoras referenciados por links relativos;
  - permanência dos links das Skills dentro de `.agents/skills/`;
  - correspondência entre o catálogo e as pastas de Skills;
  - referências a arquivos inexistentes na documentação;
  - indícios de segredos e de identificação de fontes, com revisão humana dos resultados.
- Preferir uma solução simples, compatível com o ambiente do projeto e sem dependências desnecessárias.
- Definir a saída da validação de modo que os problemas encontrados possam ser localizados por arquivo.
- Executar a validação sobre o estado atual da biblioteca e apresentar os resultados.
- Documentar como executar a validação.
- Apresentar a configuração de integração contínua como decisão a confirmar, se ela exigir serviço externo.

Critério de conclusão: existe uma validação automatizada que cobre as verificações planejadas e pode ser executada com os recursos disponíveis no ambiente do projeto, sem dependências desnecessárias. A forma de executar a validação está documentada. Os resultados encontrados foram apresentados, e os indícios de segredos e de identificação de fontes foram encaminhados para revisão humana. A configuração de integração contínua foi aplicada somente se confirmada, ou permanece registrada como decisão pendente.

Situação inicial: Pendente.

#### 5.5 — Licença e instalação

Objetivo: registrar a decisão sobre a licença e revisar as instruções de instalação para contemplar outros sistemas operacionais, preservando a instalação completa das Skills.

Arquivos envolvidos:

- arquivo de licença, se sua criação for confirmada
- `README.md`
- `.agents/skills/README.md`
- `.agents/skills/comum/standards.md`, quanto ao campo opcional `license` do frontmatter

Situação observada no planejamento:

- Não há arquivo de licença.
- As instruções de instalação usam somente exemplos em PowerShell.

Atividades:

- Registrar a ausência de licença como decisão pendente.
- Não escolher uma licença sem confirmação do usuário.
- Se o usuário definir uma licença, criar o arquivo correspondente e ajustar as referências à licença que forem necessárias.
- Revisar as instruções de instalação para indicar alternativas compatíveis com outros sistemas operacionais, além dos exemplos em PowerShell, quando isso for útil.
- Preservar as orientações para copiar todas as categorias, a pasta `comum/` e o catálogo.
- Preservar a orientação de que os links relativos dependem dessa organização.
- Conferir se os comandos apresentados correspondem à operação descrita.

Critério de conclusão: a decisão sobre a licença foi confirmada e aplicada, ou permanece registrada como pendente de confirmação. As instruções de instalação indicam alternativas compatíveis com outros sistemas operacionais quando isso for útil, e continuam orientando a cópia de todas as categorias, da pasta `comum/` e do catálogo.

Situação inicial: Pendente.

#### 5.6 — Revisão das convenções observadas

Objetivo: revisar a classificação e o contexto das convenções específicas, a redundância entre colunas de comparação e o nome do arquivo de comparação das abordagens.

Arquivos envolvidos:

- `.agents/skills/backend/java-springboot/references/evidencias-comparativas.md`
- `.agents/skills/backend/java-springboot/SKILL.md` e demais arquivos que apontam para essa referência
- `.agents/skills/backend/java-springboot/references/arquitetura-e-convencoes.md`
- `.agents/skills/backend/java-springboot/references/validacao-excecoes-e-seguranca.md`
- `.agents/skills/backend/java-springboot/references/persistencia-e-migrations.md`
- `.agents/skills/backend/rest-api-design/SKILL.md`
- `.agents/skills/database/postgresql/SKILL.md`
- `.agents/skills/database/database-modeling/SKILL.md`
- `.agents/skills/database/database-performance/SKILL.md`
- `.agents/skills/database/liquibase/SKILL.md`
- `docs/architecture-analysis.md`

Situação observada no planejamento:

- O conteúdo é mais detalhado no ecossistema Java, Spring Boot, PostgreSQL, Liquibase e Keycloak.
- Algumas convenções específicas aparecem com destaque, como inativação por `DELETE {id}/inativar` com status 202, prefixo `tb_` e envelope de erro com `uid`, `codigo` e `mensagem`.
- Em `.agents/skills/backend/java-springboot/references/evidencias-comparativas.md`, as colunas "Hexagonal modular" e "Hexagonal com módulos por contexto" descrevem organizações muito semelhantes.
- O nome desse arquivo, com "evidências", sugere rastreabilidade de origem.

Atividades:

- Revisar se as convenções específicas observadas estão claramente classificadas e vinculadas ao contexto em que se aplicam.
- Revisar se o maior detalhamento do ecossistema Java, Spring Boot, PostgreSQL, Liquibase e Keycloak está apresentado como conteúdo desse ecossistema, sem ser tratado como regra para outras tecnologias.
- Revisar a redundância entre as colunas semelhantes de `evidencias-comparativas.md`, verificando quais diferenças entre elas precisam ser preservadas.
- Avaliar se o nome `evidencias-comparativas.md` pode ser substituído por um nome que apresente a comparação como diretriz da biblioteca.
- Apresentar a renomeação para confirmação antes de aplicá-la. Se confirmada, atualizar todos os links que apontam para o arquivo.
- Preservar as alternativas técnicas e a distinção entre padrão observado, padrão recomendado, alternativa válida e abordagem a evitar.
- Verificar se o conteúdo revisado segue a política de confidencialidade.
- Verificar os links relativos e as âncoras dos arquivos alterados.

Critério de conclusão: as convenções específicas revisadas estão classificadas e vinculadas ao contexto em que se aplicam. A redundância entre as colunas semelhantes foi avaliada e tratada sem perda das diferenças técnicas relevantes. A avaliação do nome `evidencias-comparativas.md` foi apresentada, e a renomeação foi aplicada somente após confirmação, com atualização dos links. As alternativas técnicas e a distinção entre as classificações foram preservadas.

Situação inicial: Pendente.

#### 5.7 — Avaliação de novas áreas de cobertura

Objetivo: avaliar se integração contínua, implantação, observabilidade, containers e mensageria devem integrar o escopo futuro da biblioteca.

Arquivos envolvidos:

- `PROJECT-ROADMAP.md`
- `.agents/skills/README.md`
- `.agents/skills/boilerplate/software-project-creation/SKILL.md`
- Skills existentes que mencionam esses temas, como `.agents/skills/architecture/software-architecture/SKILL.md`, `.agents/skills/architecture/clean-architecture/SKILL.md` e `.agents/skills/engineering/git-workflow/SKILL.md`

Situação observada no planejamento: integração contínua, implantação, observabilidade, containers e mensageria não têm Skills dedicadas e aparecem apenas de forma breve na criação de projetos.

Atividades:

- Registrar integração contínua, implantação, observabilidade, containers e mensageria como candidatas a avaliação futura.
- Verificar a necessidade de cada área.
- Verificar a sobreposição de cada área com as Skills existentes.
- Apresentar a avaliação ao usuário antes de incluir qualquer área no escopo.
- Não criar essas Skills nesta etapa.

Critério de conclusão: as áreas candidatas foram avaliadas quanto à necessidade e à sobreposição com Skills existentes, e o resultado foi apresentado ao usuário. Nenhuma Skill nova foi criada nesta etapa. A inclusão de novas Skills no escopo ocorreu somente após aprovação do usuário, ou permanece registrada como decisão pendente.

Situação inicial: Pendente.

#### Decisões da Etapa 5 que dependem de confirmação

| Decisão | Subetapa |
| --- | --- |
| Licença da biblioteca | 5.5 |
| Destino de `prompt.md.example`: remover a menção da árvore do `README.md` ou criar o arquivo | 5.2 |
| Destino de `docs/architecture-analysis.md`: manter, consolidar ou mover o conteúdo | 5.2 |
| Renomeação de arquivos, incluindo `evidencias-comparativas.md` | 5.6 |
| Configuração de integração contínua, se exigir serviço externo | 5.4 |
| Inclusão de novas Skills para integração contínua, implantação, observabilidade, containers e mensageria | 5.7 |
| Criação de commit | 5.1 e demais subetapas, somente quando o usuário solicitar |

Critério de conclusão da Etapa 5: as subetapas 5.1 a 5.7 foram executadas na ordem definida e aprovadas. As referências e a documentação correspondem ao estado atual da biblioteca. A repetição foi revisada sem perda de orientações de segurança, confidencialidade, integridade dos dados ou conteúdo técnico útil. A validação automatizada está disponível e documentada. As convenções observadas revisadas estão classificadas conforme o contexto. As decisões pendentes foram confirmadas e aplicadas, ou permanecem registradas como pendentes. As Skills continuam compatíveis com o formato Agent Skills, e seus links permanecem válidos após a instalação.

Situação da Etapa 5: pendente. A execução de cada subetapa depende de aprovação.