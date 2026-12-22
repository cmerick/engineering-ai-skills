# Engineering AI Skills

Biblioteca versionada de conhecimentos, padrões e procedimentos de engenharia de software para agentes de inteligência artificial.

O projeto prioriza o Cursor, mantendo as Skills no formato aberto Agent Skills para facilitar a reutilização em outros agentes compatíveis.

## Objetivos

- Padronizar como agentes analisam, implementam, testam e documentam software.
- Reutilizar conhecimento técnico entre projetos.
- Separar instruções permanentes de procedimentos especializados.
- Evoluir os padrões por meio de versionamento e revisão.

## Estrutura

```text
engineering-ai-skills/
├── .agents/
│   └── skills/
│       ├── README.md
│       ├── comum/
│       │   ├── confidencialidade.md
│       │   ├── standards.md
│       │   └── skill-template.md
│       ├── boilerplate/
│       │   └── software-project-creation/
│       │       └── SKILL.md
│       ├── backend/
│       │   ├── java-springboot/
│       │   │   ├── SKILL.md
│       │   │   └── references/
│       │   ├── nodejs-typescript/
│       │   ├── spring-security-keycloak/
│       │   └── rest-api-design/
│       ├── frontend/
│       │   ├── react-typescript/
│       │   ├── react-native-expo/
│       │   ├── react-hook-form-zod/
│       │   ├── tanstack-query/
│       │   └── tailwind-css/
│       ├── database/
│       │   ├── postgresql/
│       │   ├── liquibase/
│       │   ├── database-modeling/
│       │   └── database-performance/
│       ├── architecture/
│       │   ├── clean-architecture/
│       │   ├── software-design/
│       │   └── software-architecture/
│       └── engineering/
│           ├── code-review/
│           ├── testing/
│           ├── technical-documentation/
│           └── git-workflow/
├── docs/
│   └── architecture-analysis.md
├── AGENTS.md
├── CONTRIBUTING.md
├── PROJECT-ROADMAP.md
├── prompt.md.example
└── README.md
```

Cada Skill deve ser uma pasta contendo um `SKILL.md`. Quando necessário, ela também pode conter `references/`, `scripts/` e `assets/`.

As Skills ficam agrupadas por categoria dentro de `.agents/skills/`. As categorias previstas são `frontend/`, `backend/`, `database/`, `architecture/`, `engineering/` e `boilerplate/`. Cada pasta de Skill contém um `SKILL.md`. As Skills com conteúdo elaborado e as estruturas cujo conteúdo ainda está pendente estão identificadas no [catálogo de Skills](.agents/skills/README.md).

## Documentação

| Documento | Finalidade |
| --- | --- |
| [Catálogo de Skills](.agents/skills/README.md) | Skills disponíveis, localização e finalidade. |
| [Padrões da biblioteca](.agents/skills/comum/standards.md) | Formato Agent Skills, organização e critérios de qualidade. |
| [Template de Skill](.agents/skills/comum/skill-template.md) | Estrutura inicial do `SKILL.md`. |
| [Contribuição](CONTRIBUTING.md) | Processo de criação, manutenção e revisão das Skills. |
| [Política de confidencialidade](.agents/skills/comum/confidencialidade.md) | Anonimização e proteção das fontes. |
| [Análise de abordagens arquiteturais](docs/architecture-analysis.md) | Comparação generalizada de abordagens de arquitetura e implementação. |
| [Roadmap](PROJECT-ROADMAP.md) | Escopo planejado e etapas de desenvolvimento. |
| [Instruções para agentes](AGENTS.md) | Regras globais para agentes que trabalham nesta biblioteca. |

## Compatibilidade com o Cursor

O Cursor reconhece Skills nestes locais:

| Local | Escopo |
| --- | --- |
| `~/.agents/skills/` | Usuário: todos os projetos da máquina |
| `~/.cursor/skills/` | Usuário: todos os projetos da máquina |
| `.agents/skills/` | Projeto: o repositório que contém a pasta |
| `.cursor/skills/` | Projeto: o repositório que contém a pasta |

O símbolo `~` representa o diretório do usuário, por exemplo `C:\Users\<usuario>` no Windows.

Esta biblioteca utiliza `.agents/skills/` como localização canônica para favorecer a portabilidade. O Cursor percorre esse diretório de forma recursiva, portanto as pastas de categoria servem para organização. O nome usado na invocação é o nome da pasta que contém o `SKILL.md`.

## Como utilizar as Skills no Cursor

### Estratégia principal: instalação no diretório do usuário

As Skills reutilizáveis desta biblioteca devem ser instaladas no diretório do usuário, em `~/.agents/skills/`. Assim, elas ficam disponíveis em todos os projetos abertos no Cursor nessa máquina, sem copiar os arquivos para cada repositório.

Preserve as pastas de categoria durante a instalação e inclua a pasta `comum/` e o catálogo `README.md`. Os links relativos entre Skills, o catálogo e a documentação compartilhada dependem dessa organização.

Exemplo no PowerShell, executado na raiz desta biblioteca:

```powershell
$destino = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force -Path $destino | Out-Null
Copy-Item -Path '.agents\skills\*' -Destination $destino -Recurse -Force
```

O comando copia as categorias, as Skills, a pasta `comum/` e o catálogo. Se o destino já contiver uma Skill com o mesmo caminho, a cópia substitui os arquivos dessa Skill. Confira o conteúdo existente antes de executar a cópia sobre uma instalação anterior.

Depois de atualizar a biblioteca, repita a cópia para levar as alterações à instalação do usuário.

### Instalação local por projeto

Quando uma Skill precisar acompanhar um projeto específico, instale-a em `.agents/skills/` dentro desse projeto. Essa opção é adequada quando a Skill deve ser versionada junto com o projeto, compartilhada com outras pessoas que usam o repositório ou disponibilizada em ambientes que não acessam o diretório do usuário, como agentes executados remotamente.

Exemplo no PowerShell, executado na raiz desta biblioteca, substituindo `<projeto>` pelo diretório do projeto de destino:

```powershell
$destino = Join-Path '<projeto>' '.agents\skills'
New-Item -ItemType Directory -Force -Path $destino | Out-Null
Copy-Item -Path '.agents\skills\*' -Destination $destino -Recurse -Force
```

Copie o conteúdo completo de `.agents/skills/`, incluindo todas as categorias, a pasta `comum/` e o catálogo `README.md`. O catálogo aponta para todas as Skills disponíveis, e uma Skill pode apontar para outra. Se alguma categoria ficar de fora, esses links deixam de encontrar o destino.

Evite instalar a mesma Skill no diretório do usuário e no projeto ao mesmo tempo, para não manter duas cópias com versões diferentes.

### Vínculo com a biblioteca

Como alternativa à cópia, cada pasta de categoria pode ser vinculada ao diretório correspondente desta biblioteca. Vincule também a pasta `comum/`, usada pelos links das Skills para a documentação compartilhada, e copie o catálogo para a raiz do diretório de Skills de destino. O vínculo usa os arquivos da biblioteca diretamente, e uma atualização da biblioteca passa a valer na instalação sem nova cópia. O vínculo deixa de funcionar se a biblioteca for movida ou removida.

Exemplo no PowerShell para vincular a categoria `backend` à instalação do usuário:

```powershell
$destino = Join-Path $HOME '.agents\skills'
New-Item -ItemType Directory -Force -Path $destino | Out-Null
New-Item -ItemType Junction -Path (Join-Path $destino 'backend') -Target (Join-Path (Get-Location) '.agents\skills\backend')
```

Repita o vínculo para `comum` e para todas as categorias da biblioteca:

```powershell
New-Item -ItemType Junction -Path (Join-Path $destino 'comum') -Target (Join-Path (Get-Location) '.agents\skills\comum')
Copy-Item -Path '.agents\skills\README.md' -Destination $destino
```

A mesma forma pode apontar para `.agents/skills/` de um projeto. Não crie o vínculo sobre uma pasta existente com o mesmo nome.

### Links na instalação

A documentação compartilhada pelas Skills fica em `.agents/skills/comum/`. Os links das Skills, das referências e do catálogo apontam para arquivos dentro de `.agents/skills/`. Quando a instalação preserva essa estrutura e inclui todas as categorias, `comum/` e o catálogo, esses links continuam válidos no diretório do usuário e no projeto.

### Descoberta e invocação

1. Depois de instalar ou alterar Skills, inicie uma nova sessão do Agent no Cursor.
2. Consulte a área de Skills nas configurações do Cursor para verificar se as Skills foram descobertas.
3. O agente pode selecionar uma Skill automaticamente quando a descrição corresponder à tarefa.
4. Para invocar uma Skill manualmente, digite `/` no chat do Agent e escolha o nome da Skill, por exemplo `/java-springboot`.

Ao abrir esta biblioteca no Cursor, as Skills em `.agents/skills/` ficam disponíveis como Skills do projeto.

## Princípios

1. Preferir instruções claras, verificáveis e acionáveis.
2. Distinguir requisitos obrigatórios de recomendações.
3. Evitar duplicação de conteúdo entre Skills.
4. Manter o `SKILL.md` objetivo e mover material extenso para `references/`.
5. Não presumir versões, dependências ou ferramentas que não estejam confirmadas no projeto em análise.
6. Nunca incluir credenciais, tokens, segredos ou dados sensíveis.
7. Validar comandos e scripts antes de orientar o agente a executá-los.
8. Respeitar a [política de confidencialidade, anonimização e proteção das fontes](.agents/skills/comum/confidencialidade.md). A biblioteca apresenta o conhecimento técnico de forma independente, sem identificar os projetos consultados como referência.
