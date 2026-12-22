---
name: git-workflow
description: Orienta o uso do Git no desenvolvimento de software, incluindo inspeção do estado do repositório, branches, preparação de alterações, commits, mensagens de commit, sincronização com o repositório remoto, pull requests, resolução de conflitos, arquivos ignorados e proteção contra inclusão de segredos. Utilize ao verificar alterações pendentes, criar ou atualizar branches, preparar commits quando solicitados, escrever mensagens de commit, criar ou atualizar pull requests, resolver conflitos de integração, revisar o histórico ou evitar operações destrutivas no repositório.
---

# Fluxo de trabalho com Git

## Objetivo

Trabalhar com Git de forma segura e consistente com o fluxo adotado pelo projeto, preservando o histórico, as alterações de outras pessoas e os dados sensíveis, e registrando mudanças com mensagens e pull requests claros.

Esta Skill trata do fluxo de trabalho com Git. A revisão técnica das alterações pertence à Skill [Revisão de código](../code-review/SKILL.md). A documentação técnica pertence à Skill [Documentação técnica](../technical-documentation/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). As mensagens de commit, os nomes de branches e as descrições de pull request também seguem essa política. Use exemplos com nomes genéricos e não identifique projetos consultados como referência.

## Quando utilizar

- Verificação do estado do repositório e das alterações pendentes.
- Criação ou troca de branch para uma alteração.
- Preparação de arquivos para commit.
- Criação de commits, quando solicitada.
- Escrita de mensagens de commit.
- Envio de branches ao repositório remoto, quando solicitado.
- Criação ou atualização de pull requests, quando solicitada.
- Atualização de uma branch com mudanças da branch de destino.
- Resolução de conflitos de integração.
- Configuração de arquivos ignorados.
- Consulta ao histórico de alterações.
- Avaliação de operações que podem descartar alterações ou reescrever o histórico.

## Pré-requisitos e contexto

Antes de executar operações com Git:

1. Confirme que o diretório pertence a um repositório Git e identifique a raiz do repositório.
2. Verifique o estado atual com `git status`, incluindo arquivos modificados, preparados e não rastreados.
3. Identifique a branch atual e a branch de destino das alterações.
4. Verifique se a branch acompanha uma branch remota e se há commits locais ainda não enviados.
5. Identifique as convenções do projeto para nomes de branches, mensagens de commit e pull requests.
6. Identifique o fluxo de integração adotado, como merge, squash ou rebase, quando documentado.
7. Identifique hooks configurados no repositório.
8. Identifique arquivos que não devem ser versionados, como arquivos de ambiente com segredos e artefatos gerados.
9. Identifique alterações existentes que não pertencem à tarefa atual.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Autorização para operações

Obrigatório:

- Crie commits somente quando o usuário solicitar.
- Envie alterações ao repositório remoto somente quando o usuário solicitar.
- Não altere a configuração do Git.
- Não ignore hooks com opções como `--no-verify` ou `--no-gpg-sign`, salvo solicitação explícita do usuário.
- Não use comandos interativos, como `git rebase -i` e `git add -i`, quando o ambiente não permitir entrada interativa.
- Não execute operações destrutivas ou irreversíveis, como `git push --force`, `git reset --hard`, `git checkout -- <arquivo>` e `git clean`, salvo solicitação explícita do usuário.
- Não execute envio forçado para as branches principais, como `main` ou `master`. Se o usuário solicitar esse envio, avise sobre o risco antes de prosseguir.

Quando a solicitação não deixar claro se um commit deve ser criado, pergunte antes de criá-lo.

## Inspeção do repositório

Padrões recomendados:

- Execute `git status` para ver a branch e os arquivos alterados.
- Execute `git diff` para ver alterações não preparadas e `git diff --staged` para ver alterações preparadas.
- Execute `git log` para conhecer o estilo das mensagens de commit recentes.
- Verifique se há alterações de outras tarefas antes de preparar arquivos.

Comandos de leitura, como `status`, `diff`, `log` e `show`, não alteram o repositório e podem ser usados para entender o estado atual.

## Branches

Padrões recomendados:

- Siga a convenção de nomes de branches do projeto.
- Crie a branch de trabalho a partir da branch de destino definida pelo projeto, atualizada quando possível.
- Mantenha cada branch dedicada a uma alteração coerente.
- Antes de trocar de branch, verifique se há alterações não confirmadas que possam ser afetadas.
- Preserve branches existentes usadas por outras pessoas.

Alternativa válida: trabalhar diretamente na branch atual quando o projeto adota esse fluxo e a solicitação não pede uma branch separada.

## Preparação das alterações

Padrões recomendados:

- Inclua no commit somente os arquivos relacionados à alteração.
- Revise as diferenças preparadas antes de criar o commit.
- Preserve alterações não relacionadas que já existiam no diretório de trabalho.
- Verifique arquivos não rastreados antes de adicioná-los.

Obrigatório:

- Não inclua arquivos com segredos, como `.env` com valores reais, arquivos de credenciais e chaves privadas.
- Avise o usuário quando ele solicitar a inclusão de arquivos que provavelmente contêm segredos.

Padrões recomendados para arquivos ignorados:

- Mantenha no `.gitignore` arquivos de ambiente com valores reais, dependências instaladas, artefatos de build, relatórios de cobertura e arquivos locais de ferramentas.
- Permita o versionamento de arquivos de exemplo de configuração sem segredos, como `.env.example`, quando o projeto os usa.
- Quando um arquivo com segredo já tiver sido incluído no histórico, informe o usuário. A remoção do arquivo em um novo commit não o remove do histórico, e o segredo exposto deve ser tratado como comprometido.

## Commits

Padrões recomendados:

- Crie commits com escopo coerente, reunindo alterações relacionadas a um mesmo objetivo.
- Escreva mensagens concisas que expliquem o motivo da alteração.
- Siga o estilo das mensagens existentes no repositório.
- Quando o projeto adota Conventional Commits, use o formato `<tipo>[escopo opcional]: <descrição>`, com tipos como `feat` para nova funcionalidade, `fix` para correção e `docs` para documentação, e indique mudanças incompatíveis com `!` ou com o rodapé `BREAKING CHANGE:`.
- Use o tipo adequado à natureza da mudança: uma nova funcionalidade, uma melhoria de funcionalidade existente, uma correção, uma refatoração, um teste ou uma documentação.
- Execute as validações aplicáveis antes do commit, como testes e build.

Obrigatório:

- Depois do commit, execute `git status` para confirmar o resultado.
- Se o commit falhar ou for rejeitado por um hook, corrija o problema e crie um novo commit. Não use `--amend` nesse caso.

### Alteração do último commit

Obrigatório: evite `git commit --amend`. Use-o somente quando todas estas condições forem atendidas:

1. O usuário solicitou explicitamente a alteração do último commit, ou o commit foi concluído e um hook anterior ao commit modificou automaticamente arquivos que precisam ser incluídos.
2. O último commit foi criado pelo agente na tarefa atual.
3. O commit ainda não foi enviado ao repositório remoto.

Se o commit já tiver sido enviado ao repositório remoto, não o altere com `--amend`, salvo solicitação explícita do usuário, pois isso exige envio forçado.

## Sincronização com o remoto

Padrões recomendados:

- Antes de enviar, verifique se a branch remota recebeu commits novos.
- Integre mudanças remotas pelo método adotado pelo projeto.
- Ao enviar uma branch nova, configure o acompanhamento da branch remota quando o envio for solicitado.

Obrigatório: envie alterações somente quando solicitado.

Abordagem a evitar: envio forçado sobre branches compartilhadas, pois pode remover commits de outras pessoas. Quando a reescrita de uma branch própria for solicitada, prefira `--force-with-lease`, que recusa o envio se a branch remota tiver commits desconhecidos localmente.

## Pull requests

Quando a criação de um pull request for solicitada:

1. Verifique o estado do repositório e as alterações pendentes.
2. Verifique se a branch acompanha uma branch remota e se está atualizada.
3. Consulte o histórico e as diferenças entre a branch e a branch de destino, considerando todos os commits que serão incluídos.
4. Envie a branch ao remoto, quando necessário e autorizado.
5. Crie o pull request com título e descrição que representem todas as alterações incluídas.

Padrões recomendados para a descrição:

- resumo das alterações e do motivo;
- plano ou resultado dos testes e das validações;
- mudanças incompatíveis, migrations e configurações necessárias;
- pendências e pontos que precisam de decisão.

Siga o modelo de pull request do projeto, quando existir.

## Conflitos

Padrões recomendados:

- Identifique os arquivos em conflito com `git status`.
- Entenda as duas versões antes de escolher o conteúdo final.
- Preserve o comportamento pretendido pelas duas alterações quando forem compatíveis.
- Em migrations, preserve a ordem e a identificação das alterações já aplicadas.
- Depois de resolver, execute as validações aplicáveis.
- Quando o conflito envolver decisões de comportamento incompatíveis, apresente o conflito e solicite confirmação.

Abordagem a evitar: resolver conflitos escolhendo integralmente um dos lados sem verificar o comportamento perdido.

## Histórico e reversão

Padrões recomendados:

- Use `git log`, `git show` e `git blame` para entender a origem de uma alteração.
- Para desfazer uma alteração já compartilhada, prefira criar um commit de reversão com `git revert`, que preserva o histórico.
- Informe tags usadas como referência histórica sem alterá-las, salvo solicitação.

## Diretrizes

### Obrigatórias

- Crie commits e envie alterações ao remoto somente quando solicitado.
- Não altere a configuração do Git.
- Não ignore hooks sem solicitação explícita.
- Não execute operações destrutivas ou que reescrevam histórico compartilhado sem solicitação explícita.
- Não inclua segredos em commits, mensagens ou pull requests.
- Preserve alterações existentes que não pertencem à tarefa.
- Use `--amend` somente nas condições definidas nesta Skill.
- Respeite as convenções de branches, commits e pull requests do projeto.

### Recomendações

- Inspecione o estado e as diferenças antes de preparar alterações.
- Mantenha commits coesos e mensagens que expliquem o motivo.
- Siga o estilo de mensagens do repositório.
- Revise conflitos preservando o comportamento pretendido.
- Confirme o resultado depois de cada operação que altera o repositório.

## Procedimento

1. Verifique o estado do repositório, a branch atual e as alterações pendentes.
2. Identifique as convenções do projeto e a solicitação do usuário.
3. Separe as alterações da tarefa das alterações não relacionadas.
4. Verifique se há arquivos com segredos ou arquivos que devem ser ignorados.
5. Quando um commit for solicitado, prepare os arquivos relacionados, revise as diferenças e crie o commit com mensagem adequada.
6. Confirme o resultado com `git status`.
7. Quando o envio ou o pull request forem solicitados, verifique a relação com o remoto e execute a operação.
8. Informe as operações realizadas, os commits criados e as pendências.

## Exemplos

Exemplo fictício de inspeção antes de um commit solicitado:

```bash
git status
git diff
git diff --staged
git log --oneline -10
```

Exemplo fictício de mensagens no formato Conventional Commits, usado quando o projeto adota essa convenção:

```text
feat(cadastro): adiciona consulta de cadastros por documento

fix(cadastro): impede registro de documento duplicado

docs: atualiza instruções de configuração do ambiente
```

Exemplo fictício de `.gitignore`:

```gitignore
.env
.env.*
!.env.example
node_modules/
dist/
build/
coverage/
```

Exemplo fictício de descrição de pull request:

```markdown
## Resumo

- Adiciona a consulta de cadastros por documento.
- Rejeita o registro de documentos duplicados com o status de conflito definido pela API.

## Plano de testes

- [x] Testes unitários do serviço de cadastro
- [x] Teste do endpoint com documento inexistente
- [ ] Verificação manual em ambiente de homologação
```

## Validação

- Commits e envios ao remoto foram realizados somente quando solicitados.
- O commit contém somente as alterações relacionadas à tarefa.
- Nenhum arquivo com segredo foi incluído.
- A mensagem de commit segue o estilo do repositório.
- Hooks foram executados sem opções que os ignorem.
- Nenhuma operação destrutiva foi executada sem solicitação explícita.
- `git status` confirma o estado esperado depois da operação.
- O pull request, quando criado, descreve todas as alterações incluídas e informa as validações.
- Mensagens, branches e descrições respeitam a política de confidencialidade.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Revisão técnica das alterações | [code-review](../code-review/SKILL.md) |
| Documentação técnica | [technical-documentation](../technical-documentation/SKILL.md) |
| Execução de testes antes da integração | [testing](../testing/SKILL.md) |
| Migrations e alterações já aplicadas | [liquibase](../../database/liquibase/SKILL.md) |

## Referências

- [Documentação do Git](https://git-scm.com/docs)
- [Git: gitignore](https://git-scm.com/docs/gitignore)
- [Git: push](https://git-scm.com/docs/git-push)
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/pt-br/v1.0.0/)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
