---
name: software-project-creation
description: Orienta agentes na concepção, no planejamento, na arquitetura, na estruturação e na inicialização de novos projetos de software, de forma independente de tecnologia, linguagem, framework e arquitetura. Utilize ao criar um novo sistema, iniciar um produto, estruturar uma aplicação, definir a arquitetura, elaborar o planejamento técnico, organizar módulos ou preparar a fundação de um projeto, desde o levantamento inicial até a primeira versão executável.
---

# Criação de projetos de software

## Objetivo

Transformar uma necessidade ou ideia em uma aplicação tecnicamente bem estruturada, documentada, organizada e preparada para evolução.

Esta Skill conduz o agente desde o levantamento inicial até a preparação da primeira versão executável. Ela é responsável pela visão global do projeto e é agnóstica em relação a tecnologias, linguagens, frameworks e arquiteturas. As orientações específicas de implementação ficam nas Skills especializadas disponíveis na biblioteca.

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Use exemplos fictícios e independentes. Não mencione projetos utilizados como referência, empresas, clientes, produtos ou repositórios de origem, nem reproduza caminhos ou identificadores internos.

## Quando utilizar

Utilize esta Skill quando a tarefa envolver:

- criação de um novo sistema;
- inicialização de um produto;
- estruturação de uma aplicação;
- definição de arquitetura para um projeto novo;
- planejamento técnico de um projeto;
- organização inicial de módulos e diretórios;
- preparação da fundação de um projeto, com configuração, dependências e primeira execução.

Para alterar uma funcionalidade de um projeto existente, use a Skill especializada da tecnologia envolvida, quando ela estiver disponível.

## Pré-requisitos e contexto

Antes de propor soluções:

- reúna as informações fornecidas pelo usuário sobre o problema, os usuários e o escopo;
- identifique restrições já definidas, como tecnologias obrigatórias, ambiente de hospedagem, prazo ou integrações existentes;
- verifique o diretório de destino e se ele já contém arquivos;
- consulte o [catálogo de Skills](../../README.md) e as pastas em `.agents/skills/` para identificar as Skills especializadas disponíveis.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

- Não mencione os nomes dos projetos utilizados como referência.
- Não revele empresas, clientes, produtos ou repositórios de origem.
- Não reproduza caminhos ou identificadores internos.
- Não atribua padrões arquiteturais a projetos específicos.
- Não copie estruturas exclusivas sem avaliação e generalização.
- Utilize exemplos fictícios e independentes.
- Não modifique os projetos utilizados como referência.

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. Solicitação explícita do usuário para a tarefa atual.
3. Regras e convenções existentes no repositório e no módulo em questão.
4. Diretrizes específicas da Skill aplicável.
5. Recomendações gerais de engenharia de software.

Se o conflito envolver uma mudança arquitetural relevante, quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada às necessidades do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável, cuja escolha depende do contexto. |
| Abordagem a evitar | Implementação que traz complexidade, risco ou custo desproporcional. |

As arquiteturas e tecnologias citadas nesta Skill são alternativas. Nenhuma delas é obrigatória sem justificativa baseada nas necessidades do projeto.

## Integração com outras Skills

Antes de propor ou implementar tecnologias específicas, verifique quais Skills estão disponíveis na biblioteca. Consulte o [catálogo de Skills](../../README.md) e liste as pastas de `.agents/skills/`, pois o catálogo pode não refletir todas as Skills existentes ou planejadas.

Regras de integração:

1. Esta Skill é responsável pela visão global: descoberta, escolhas técnicas, arquitetura, estrutura, planejamento e fundação.
2. As Skills especializadas são responsáveis pelas orientações técnicas específicas de cada tecnologia ou disciplina.
3. Não duplique o conteúdo das Skills especializadas. Indique a Skill aplicável e siga suas convenções durante a implementação.
4. Não presuma que uma Skill existe sem verificar sua disponibilidade. Skills previstas no roadmap podem ainda não existir.
5. Quando não houver Skill especializada, utilize conhecimento técnico geral e a documentação oficial da tecnologia, e registre as decisões importantes.
6. Resolva conflitos conforme a precedência definida nesta Skill e na política global.

Exemplos de encaminhamento, quando a Skill correspondente estiver disponível:

| Necessidade | Skill especializada |
| --- | --- |
| Backend com Java e Spring Boot | [Skill de Java e Spring Boot](../../backend/java-springboot/SKILL.md) |
| Frontend com React e TypeScript | [Skill de React e TypeScript](../../frontend/react-typescript/SKILL.md) |
| Aplicação mobile com React Native | [Skill de React Native e Expo](../../frontend/react-native-expo/SKILL.md) |
| Backend em JavaScript ou TypeScript com Node.js | [Skill de Node.js e TypeScript](../../backend/nodejs-typescript/SKILL.md) |
| Modelagem e persistência com PostgreSQL | [Skill de PostgreSQL](../../database/postgresql/SKILL.md) |
| Migrations com Liquibase | [Skill de Liquibase](../../database/liquibase/SKILL.md) |
| Segurança e autenticação com Keycloak | [Skill de Spring Security e Keycloak](../../backend/spring-security-keycloak/SKILL.md) |

Esses exemplos indicam possíveis encaminhamentos e não representam uma lista obrigatória de tecnologias.

## Fluxo de trabalho

Trabalhe por etapas, com validação progressiva do usuário.

### Etapa 1 — Descoberta

Entenda o problema, os objetivos, os usuários, as funcionalidades e as restrições.

Antes de propor qualquer implementação, levante:

- o problema que o projeto pretende resolver;
- o objetivo principal;
- os usuários e suas necessidades;
- as funcionalidades esperadas;
- as regras de negócio conhecidas;
- as integrações externas necessárias;
- as restrições técnicas e operacionais;
- o porte e a complexidade esperados;
- os requisitos não funcionais, como desempenho, disponibilidade, segurança, volume de dados e acessibilidade.

Obrigatório:

- Quando faltarem informações importantes, faça perguntas objetivas ao usuário, agrupadas para evitar interrupções repetidas.
- Não invente requisitos nem regras de negócio.
- Diferencie claramente requisitos confirmados, premissas adotadas, decisões pendentes e sugestões técnicas.

Resultado esperado: visão inicial do projeto e requisitos identificados, organizados nestas quatro categorias.

### Etapa 2 — Planejamento técnico

Avalie tecnologias, arquitetura, integrações, infraestrutura e requisitos não funcionais.

#### Viabilidade técnica

Considere, quando aplicável:

- linguagens de programação;
- frameworks e bibliotecas;
- bancos de dados;
- sistemas de autenticação e autorização;
- integrações externas;
- infraestrutura e hospedagem;
- ferramentas de desenvolvimento;
- estratégias de testes;
- monitoramento e observabilidade;
- custos operacionais e complexidade de manutenção.

Obrigatório:

- Escolha tecnologias a partir das necessidades do projeto, da experiência da equipe, das restrições existentes e do custo de manutenção.
- Não assuma que a stack habitual do desenvolvedor é obrigatoriamente a melhor opção.
- Justifique as escolhas relevantes e apresente alternativas quando houver diferenças significativas entre elas.
- Verifique a compatibilidade entre as versões das dependências propostas e se elas têm manutenção ativa.

Quando o usuário já tiver definido uma tecnologia, respeite essa decisão e registre limitações relevantes.

#### Definição arquitetural

Defina uma arquitetura proporcional às necessidades do projeto. Avalie abordagens como:

| Abordagem | Quando considerar |
| --- | --- |
| Arquitetura em camadas | Aplicações com regras de complexidade moderada e fluxo previsível entre entrada, regras e persistência. |
| Clean Architecture | Domínios com regras complexas que precisam permanecer independentes de frameworks e infraestrutura. |
| Arquitetura hexagonal | Aplicações que dependem de várias integrações substituíveis ou que precisam isolar o domínio de detalhes externos. |
| Monólito modular | Sistemas com vários contextos de negócio que se beneficiam de limites claros entre módulos em um único deploy. |
| Microsserviços | Partes do sistema com necessidades independentes de escala, implantação ou equipe, quando o custo operacional for justificável. |
| Arquitetura orientada a eventos | Fluxos assíncronos, integração desacoplada entre módulos ou necessidade de reagir a mudanças de estado. |
| Backend for Frontend | Clientes diferentes, como web e mobile, com necessidades distintas de composição de dados. |

Outras abordagens pertinentes podem ser consideradas quando atenderem melhor ao projeto.

A arquitetura deve considerar:

- complexidade do domínio;
- quantidade de módulos;
- acoplamento;
- separação de responsabilidades;
- evolução do sistema;
- testabilidade;
- escalabilidade;
- necessidades de implantação;
- capacidade de manutenção.

Obrigatório:

- Não utilize arquiteturas complexas apenas por serem consideradas modernas.
- Documente a arquitetura escolhida e justifique as decisões.

Abordagem a evitar: microsserviços, mensageria ou camadas adicionais sem necessidade demonstrada pelo domínio, pela escala ou pela operação.

#### Segurança

Considere a segurança desde o início. Avalie:

- autenticação;
- autorização;
- controle de acesso por recurso e por titular dos dados;
- gestão de sessões e tokens;
- proteção de dados sensíveis;
- armazenamento de segredos fora de arquivos versionados;
- validação de entradas no servidor;
- proteção contra vulnerabilidades comuns, como injeção, falhas de controle de acesso e exposição de dados;
- auditoria de operações relevantes;
- segurança das integrações externas.

Obrigatório: a autorização deve ser aplicada no servidor. Esconder funcionalidades na interface não representa controle de autorização.

#### Infraestrutura e ambientes

Planeje os ambientes necessários para desenvolvimento e operação. Considere:

- desenvolvimento local;
- homologação;
- produção;
- variáveis de ambiente;
- gerenciamento de configurações;
- containers;
- persistência de dados;
- redes;
- reverse proxy;
- CI/CD;
- logs;
- métricas;
- monitoramento;
- backup e recuperação.

Obrigatório: não introduza Docker, Kubernetes, serviços em nuvem ou ferramentas de infraestrutura automaticamente. Avalie a necessidade e a complexidade antes de recomendar.

Resultado esperado: proposta técnica justificada, com tecnologias, arquitetura, segurança, infraestrutura, alternativas relevantes e decisões pendentes.

### Etapa 3 — Estruturação

Defina módulos, diretórios, responsabilidades, contratos e modelagem de dados.

#### Organização estrutural

Considere:

- estrutura de diretórios;
- organização por domínio, módulo ou camada;
- separação entre frontend e backend;
- organização de componentes;
- organização de serviços;
- contratos e modelos de dados;
- configurações por ambiente;
- arquivos de infraestrutura;
- testes;
- documentação.

Obrigatório:

- A estrutura deve refletir a arquitetura escolhida.
- Não crie diretórios, camadas e abstrações sem responsabilidade clara.

Apresente a estrutura proposta em forma de árvore e descreva a responsabilidade de cada diretório principal. Use nomes genéricos nos exemplos, como:

```text
aplicacao/
├── src/
│   ├── cadastro/
│   ├── recurso/
│   └── compartilhado/
├── tests/
├── docs/
└── README.md
```

#### Modelagem de dados

Quando existir persistência, planeje o modelo de dados. Considere:

- entidades;
- atributos;
- relacionamentos;
- cardinalidade;
- restrições;
- índices;
- integridade referencial;
- estratégia de identificadores;
- auditoria;
- exclusão lógica, quando necessária;
- estratégia de migrations;
- requisitos de concorrência e consistência transacional.

Obrigatório: quando a modelagem representar uma decisão relevante, apresente-a e obtenha validação do usuário antes de implementar o banco de dados.

#### Contratos

Defina os contratos principais entre as partes do sistema, como APIs, eventos e integrações externas, incluindo formato de erros e regras de compatibilidade quando aplicável.

#### Documentação

Defina a documentação inicial necessária e proporcional ao porte do projeto. Avalie a necessidade de:

- `README.md`;
- documento de visão do produto;
- requisitos funcionais e não funcionais;
- documento de arquitetura;
- diagramas de arquitetura;
- modelagem de dados;
- contratos de API;
- decisões arquiteturais (ADR);
- guia de desenvolvimento;
- guia de configuração do ambiente;
- procedimentos de execução e implantação;
- backlog inicial.

Obrigatório:

- Não crie documentos vazios ou apenas para preencher uma estrutura.
- Mantenha a documentação coerente com a implementação.

Padrão recomendado: registre decisões arquiteturais relevantes em ADRs curtos, com contexto, decisão, alternativas consideradas e consequências.

Resultado esperado: estrutura arquitetural documentada, com módulos, diretórios, responsabilidades, contratos, modelagem de dados e lista de documentos a produzir.

### Etapa 4 — Planejamento de execução

Transforme os requisitos em um planejamento executável.

Quando aplicável, produza:

- épicos;
- funcionalidades;
- histórias de usuário;
- tarefas técnicas;
- critérios de aceite;
- dependências;
- prioridades;
- marcos de entrega;
- sequência de implementação.

Obrigatório:

- Separe a primeira versão funcional das melhorias futuras.
- Evite criar um backlog excessivamente detalhado antes de compreender o escopo.
- Não implemente funcionalidades antes da aprovação do planejamento correspondente.

Resultado esperado: plano de implementação com escopo da primeira versão, prioridades, dependências e critérios de aceite.

### Etapa 5 — Fundação do projeto

Depois que as decisões fundamentais forem aprovadas, crie a estrutura inicial.

Conforme aplicável, a inicialização contempla:

- configuração dos projetos;
- dependências iniciais;
- estrutura de diretórios;
- configurações de ambiente, com arquivos de exemplo sem segredos;
- conexão com infraestrutura;
- configuração de persistência;
- migrations iniciais;
- configuração de testes;
- verificação de execução;
- documentação de inicialização.

Durante a implementação, aplique as convenções das Skills especializadas disponíveis para as tecnologias escolhidas.

Obrigatório:

- Não implemente todas as funcionalidades do produto durante esta etapa. O objetivo é entregar uma fundação funcional e coerente com as decisões aprovadas.
- Não inclua credenciais, tokens ou segredos em arquivos versionados.
- Se o diretório de destino já contiver arquivos, verifique o conteúdo antes de criar ou sobrescrever qualquer arquivo.

Resultado esperado: projeto executável e validado, com a estrutura, as configurações e a documentação inicial previstas.

### Etapa 6 — Validação

Execute os testes e verifique a consistência entre implementação, arquitetura e documentação.

Verifique:

- se o projeto inicia e executa com os comandos documentados;
- se os testes configurados passam;
- se a estrutura criada corresponde à arquitetura aprovada;
- se a documentação descreve a configuração e a execução reais;
- se nenhum segredo foi incluído em arquivos versionados;
- se as decisões aprovadas foram registradas.

Informe as verificações que não puderam ser executadas e o motivo.

Resultado esperado: fundação aprovada para iniciar o desenvolvimento funcional.

### Regras de progressão

Obrigatório:

- Não avance automaticamente por todas as etapas.
- Apresente os resultados de cada etapa.
- Solicite aprovação quando houver decisões estruturais relevantes, como arquitetura, tecnologias principais, modelagem de dados e escopo da primeira versão.
- Permita que o usuário solicite ajustes antes de avançar.
- Não bloqueie decisões simples e reversíveis com perguntas desnecessárias.
- Registre as decisões aprovadas, por exemplo no documento de arquitetura ou em ADRs.
- Não implemente funcionalidades antes da aprovação do planejamento correspondente.

Quando o usuário pedir explicitamente para executar várias etapas sem interrupção, siga essa solicitação e apresente ao final as decisões tomadas, as premissas adotadas e as pendências.

## Diretrizes

### Obrigatórias

- Compreenda o problema e os requisitos antes de propor a implementação.
- Diferencie requisitos confirmados, premissas, decisões pendentes e sugestões técnicas.
- Justifique escolhas relevantes de tecnologia e arquitetura.
- Mantenha a arquitetura e a infraestrutura proporcionais às necessidades do projeto.
- Aplique autorização no servidor para operações que exigem permissão.
- Mantenha segredos fora dos arquivos versionados.
- Valide a modelagem de dados com o usuário quando ela representar uma decisão relevante.
- Siga o fluxo por etapas e as regras de progressão.
- Verifique a disponibilidade das Skills especializadas antes de utilizá-las.
- Respeite a política de confidencialidade em todos os artefatos produzidos.

### Recomendações

Oriente a criação do projeto considerando:

- simplicidade arquitetural;
- separação de responsabilidades;
- baixo acoplamento;
- alta coesão;
- testabilidade;
- manutenibilidade;
- segurança;
- consistência de dados;
- observabilidade;
- evolução incremental;
- compatibilidade entre dependências;
- documentação atualizada.

### Abordagens a evitar

- overengineering;
- abstrações prematuras;
- microsserviços sem justificativa;
- duplicação de responsabilidades;
- dependências desnecessárias;
- complexidade operacional desproporcional;
- implementações especulativas;
- criação de funcionalidades não solicitadas;
- documentos vazios criados apenas para completar uma estrutura.

## Exemplos

Exemplo fictício de registro da descoberta:

| Categoria | Conteúdo |
| --- | --- |
| Requisitos confirmados | Usuários cadastram e consultam solicitações. Apenas o responsável pela solicitação pode alterá-la. |
| Premissas adotadas | O volume inicial é pequeno e permite uma única aplicação implantável. |
| Decisões pendentes | Definir se haverá integração com serviço externo de notificação. |
| Sugestões técnicas | Usar banco relacional, pois os dados têm relacionamentos e exigem integridade referencial. |

Exemplo fictício de decisão arquitetural:

> Arquitetura em camadas em uma única aplicação. O domínio possui poucas regras e um único contexto de negócio. A separação em camadas atende à testabilidade e à manutenção sem o custo de módulos ou serviços independentes. Um monólito modular pode ser adotado no futuro se surgirem novos contextos com limites próprios.

## Validação

Antes de concluir o trabalho com esta Skill, confirme:

- os resultados de cada etapa executada foram apresentados ao usuário;
- as decisões estruturais relevantes foram aprovadas e registradas;
- requisitos confirmados, premissas, decisões pendentes e sugestões técnicas estão separados;
- as escolhas de tecnologia e arquitetura têm justificativa ligada às necessidades do projeto;
- a estrutura inicial corresponde à arquitetura aprovada;
- a fundação executa com os comandos documentados e os testes configurados passam, ou as verificações não executadas foram informadas;
- a documentação é proporcional ao projeto e coerente com a implementação;
- as Skills especializadas utilizadas estavam disponíveis;
- nenhum segredo foi incluído em arquivos versionados;
- nenhum artefato identifica projetos utilizados como referência.

## Referências

- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
- Documentação oficial das tecnologias escolhidas para o projeto.
