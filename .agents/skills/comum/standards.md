# Padrões da biblioteca

## Idioma

- Documentação e instruções devem ser escritas em português do Brasil por padrão.
- Nomes técnicos, identificadores, comandos e termos consagrados podem permanecer em inglês.
- Exemplos de código devem seguir as convenções da linguagem utilizada.

## Formato Agent Skills

Cada Skill segue a [especificação Agent Skills](https://agentskills.io/specification).

- Uma Skill é uma pasta que contém, obrigatoriamente, o arquivo `SKILL.md`.
- O `SKILL.md` começa com frontmatter YAML delimitado por `---` e continua com as instruções em Markdown.
- A pasta pode conter `references/` para documentação complementar, `scripts/` para código executável e `assets/` para arquivos estáticos. Outros arquivos podem existir quando forem necessários.

### Frontmatter

| Campo | Obrigatório | Regras |
| --- | --- | --- |
| `name` | Sim | De 1 a 64 caracteres. Somente letras minúsculas, números e hífens. Não pode começar nem terminar com hífen, nem conter hífens consecutivos. Deve ser igual ao nome da pasta que contém o `SKILL.md`. |
| `description` | Sim | De 1 a 1024 caracteres. Descreve o que a Skill faz e em quais situações deve ser utilizada, com termos que ajudem o agente a reconhecer a tarefa. |
| `license` | Não | Nome da licença ou referência a um arquivo de licença incluído na Skill. |
| `compatibility` | Não | Até 500 caracteres. Requisitos de ambiente, quando existirem. |
| `metadata` | Não | Mapeamento de chaves e valores textuais para metadados adicionais. |
| `allowed-tools` | Não | Lista de ferramentas previamente aprovadas, separadas por espaço. Campo experimental. |

Os campos opcionais devem ser usados somente quando houver informação correspondente.

## Organização

- As Skills ficam em `.agents/skills/<categoria>/<nome-da-skill>/SKILL.md`.
- As categorias são `frontend`, `backend`, `database`, `architecture`, `engineering` e `boilerplate`.
- A categoria `boilerplate` reúne Skills de concepção, estruturação e inicialização de projetos.
- Uma Skill deve representar uma capacidade ou procedimento coerente.
- O nome da Skill deve ser único na biblioteca, mesmo entre categorias diferentes, porque a invocação usa o nome da pasta da Skill.
- Toda Skill disponível deve constar no [catálogo de Skills](../README.md).
- A documentação compartilhada pelas Skills fica em `.agents/skills/comum/`, para acompanhar a instalação das Skills.
- Os links das Skills para essa documentação, para o catálogo e para outras Skills devem ser relativos e permanecer dentro de `.agents/skills/`.
- Não use nas Skills links para arquivos fora de `.agents/skills/`, porque esses arquivos não acompanham a instalação.
- Não crie diretórios vazios sem necessidade.

## Conteúdo

- Priorizar instruções verificáveis e exemplos realistas.
- Informar versões somente quando forem relevantes e confirmadas.
- Explicar exceções e trade-offs importantes.
- Referenciar documentação oficial para detalhes sujeitos a mudanças.
- Não duplicar integralmente documentação de frameworks.
- Distinguir padrão observado, padrão recomendado, alternativa válida e abordagem a evitar.
- Apresentar o conteúdo como diretriz técnica da biblioteca, sem atribuí-lo a projetos usados como referência.
- Usar exemplos com nomes fictícios e genéricos.
- Confirmar que referências a arquivos e âncoras existem.
- Manter no `SKILL.md` as instruções essenciais e mover detalhes extensos para `references/`. Como referência de tamanho, prefira manter o `SKILL.md` com até 500 linhas.
- Referenciar os arquivos de `references/` a partir do `SKILL.md`, para que o agente saiba quando consultá-los.

## Critérios de qualidade

Use esta lista na criação, na manutenção e na revisão de uma Skill.

### Finalidade e escopo

- [ ] A Skill tem uma finalidade definida e reutilizável.
- [ ] A finalidade não duplica o conteúdo de outra Skill. Sobreposições foram resolvidas com limites explícitos e referências entre as Skills.
- [ ] A Skill está na categoria adequada e registrada no catálogo.

### Metadados

- [ ] O frontmatter contém `name` e `description`.
- [ ] O `name` segue as regras do formato Agent Skills e é igual ao nome da pasta.
- [ ] A `description` informa o que a Skill faz e quando utilizá-la, dentro do limite de 1024 caracteres.

### Instruções

- [ ] As instruções são específicas, operacionais e verificáveis.
- [ ] Regras obrigatórias e recomendações estão separadas.
- [ ] Padrão observado, padrão recomendado, alternativa válida e abordagem a evitar são distinguíveis quando houver mais de uma abordagem.
- [ ] Um padrão observado não é apresentado como obrigatório apenas por ter sido identificado.
- [ ] O procedimento indica a inspeção do projeto antes da alteração e a validação ao final.
- [ ] Comandos informam pré-requisitos e efeitos esperados.
- [ ] Versões, dependências e ferramentas são citadas somente quando confirmadas ou quando a orientação indica como verificá-las no projeto.
- [ ] Há critérios de validação que permitem verificar o resultado.

### Referências e arquivos

- [ ] Os arquivos e as âncoras referenciados existem.
- [ ] Os caminhos relativos estão corretos para a localização da Skill e apontam para arquivos que acompanham a instalação.
- [ ] Referências externas apontam para documentação oficial sempre que possível.
- [ ] Scripts tratam erros, explicam seus efeitos e não executam operações destrutivas sem autorização.

### Confidencialidade e segurança

- [ ] O conteúdo segue a [política de confidencialidade, anonimização e proteção das fontes](confidencialidade.md).
- [ ] Exemplos usam nomes fictícios e genéricos.
- [ ] Nenhum arquivo contém credenciais, tokens, chaves privadas, segredos ou dados sensíveis.
- [ ] Não há contradições com outras Skills nem com as instruções globais da biblioteca.
- [ ] Os links da Skill apontam somente para arquivos dentro de `.agents/skills/` e continuam válidos após a instalação.

## Confidencialidade

A criação e a manutenção das Skills seguem a [política de confidencialidade, anonimização e proteção das fontes](confidencialidade.md).

## Segurança

- Não armazenar segredos, tokens, chaves privadas ou credenciais.
- Scripts devem explicar o que fazem antes de operações destrutivas.
- Não executar comandos destrutivos sem autorização explícita do usuário.
