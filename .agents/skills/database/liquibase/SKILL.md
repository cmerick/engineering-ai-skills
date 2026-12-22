---
name: liquibase
description: Orienta a criação, a manutenção e a revisão de migrations de banco de dados com Liquibase. Utilize ao criar ou alterar changelogs e changesets, incluir arquivos SQL, definir rollback, organizar changelogs mestres, usar contextos para cargas por ambiente, definir precondições, corrigir falhas de checksum, configurar a execução do Liquibase na aplicação ou validar a aplicação das migrations no ambiente de desenvolvimento.
---

# Liquibase

## Objetivo

Criar e manter migrations com Liquibase de forma consistente com a organização dos changelogs, o formato e as convenções do projeto, preservando o histórico das migrations já aplicadas.

Esta Skill trata da escrita e da organização das migrations com Liquibase. Os tipos de dados, as restrições e os recursos SQL do PostgreSQL pertencem à Skill [PostgreSQL](../postgresql/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação de migrations para novas tabelas, colunas, restrições, índices ou cargas de dados.
- Alteração de estrutura registrada em migration.
- Organização de changelogs mestres e inclusão de arquivos de migration.
- Definição de rollback das migrations.
- Cargas de dados específicas por ambiente, controladas por contextos.
- Uso de precondições para controlar a execução de changesets.
- Análise de falhas na aplicação das migrations, como divergência de checksum.
- Configuração da execução do Liquibase pela aplicação.
- Revisão de migrations antes da integração.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique a versão do Liquibase usada pelo projeto e como ele é executado: pela inicialização da aplicação, por plugin de build ou por linha de comando.
2. Identifique a aplicação responsável pela evolução do esquema. Uma aplicação pode não executar migrations quando o esquema pertence a outra aplicação responsável pelo mesmo banco.
3. Identifique a organização dos changelogs, conforme [Organização dos changelogs](#organização-dos-changelogs).
4. Localize o changelog mestre e verifique como os arquivos são incluídos.
5. Localize migrations semelhantes e observe o formato, os nomes de arquivos, os identificadores e autores dos changesets, o uso de SQL externo e a presença de rollback.
6. Verifique o banco de destino e sua versão, e os schemas usados.
7. Verifique os contextos usados para cargas por ambiente e como o filtro de contexto é configurado em cada ambiente.
8. Verifique se o Liquibase usa usuário próprio do banco, separado do usuário da aplicação.
9. Identifique como aplicar as migrations no ambiente de desenvolvimento.

Se o projeto usa outra ferramenta de migração, como as migrations de um ORM, siga essa ferramenta.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no projeto alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver perda de dados, integridade, alteração de migrations já aplicadas ou execução em ambientes compartilhados, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o projeto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Organização dos changelogs

Padrões observados:

| Organização | Descrição |
| --- | --- |
| Master único com SQL e rollback | Migrations em YAML referenciam arquivos SQL de alteração e de rollback. Os nomes dos arquivos podem combinar data e descrição. Cargas por ambiente podem usar contextos. |
| Um master por banco | Aplicações com várias fontes de dados mantêm um changelog mestre para cada banco. |
| Migrations por módulo | O changelog mestre fica no módulo de composição e inclui migrations de plataforma, de eventos e de cada contexto. Os arquivos ficam nos recursos do módulo correspondente. O Liquibase pode usar usuário próprio, separado do usuário da aplicação. |
| Sem Liquibase | A aplicação não inclui Liquibase e não altera o esquema automaticamente quando a evolução do esquema pertence a outra aplicação responsável pelo mesmo banco. |

Obrigatório:

- Registre as alterações no changelog e no local usados pela aplicação responsável pelo banco.
- Inclua os novos arquivos no changelog mestre correspondente, quando a organização do projeto exigir inclusão explícita.
- Em aplicações com várias fontes de dados, registre a migration no changelog do banco afetado.
- Quando a evolução do esquema pertence a outra aplicação, registre a alteração nas migrations dessa aplicação, sem introduzir migrations na aplicação que apenas usa o banco.

Padrões recomendados:

- Siga o padrão de nomes de arquivos do projeto, como a combinação de data e descrição.
- Mantenha os arquivos de migration no diretório do módulo ou contexto a que pertencem.
- Preserve a ordem de inclusão dos arquivos no changelog mestre. Acrescente novas inclusões na posição coerente com as dependências entre as alterações.

Quando o changelog mestre usa inclusão de diretório, como `includeAll`, os arquivos são incluídos em ordem alfabética pelo caminho. Nesse caso, o nome dos arquivos determina a ordem de execução.

## Changesets

Um changeset é a unidade de alteração do Liquibase. Ele é identificado pela combinação de `id`, `author` e caminho do arquivo de changelog. O `id` não determina a ordem de execução; a ordem segue a posição no changelog.

O Liquibase registra os changesets executados na tabela `DATABASECHANGELOG` e armazena um checksum de cada um. Na execução seguinte, compara o checksum registrado com o conteúdo atual do changeset. Por padrão, cada changeset é executado uma única vez.

Obrigatório:

- Use `id` e `author` conforme a convenção do projeto, mantendo a identificação única de cada changeset.
- Preserve os changesets já aplicados. Registre uma mudança posterior em um novo changeset.
- Não altere o conteúdo de changesets já aplicados em ambientes compartilhados, porque a alteração provoca divergência de checksum e impede a execução das migrations seguintes.

Padrões recomendados:

- Mantenha em cada changeset uma alteração coerente, que possa ser verificada e revertida como unidade. A documentação do Liquibase recomenda um tipo de alteração por changeset, para evitar que falhas em comandos confirmados automaticamente deixem o banco em estado inesperado.
- Use comentários para explicar o motivo de alterações que não sejam evidentes.
- Use `runOnChange` ou `runAlways` somente quando a reexecução do changeset for intencional, como em definições de views ou funções que o projeto atualiza dessa forma.

## Formato das migrations

Alternativas válidas:

| Formato | Características |
| --- | --- |
| Changelog em YAML, XML ou JSON com alterações declarativas | O Liquibase gera o SQL e pode gerar rollback automático para vários tipos de alteração. |
| Changelog em YAML, XML ou JSON com `sqlFile` | O SQL fica em arquivo externo, referenciado pelo changeset. Adequado a SQL específico do banco. |
| Changelog em SQL formatado | O SQL fica no próprio arquivo, com comentários que identificam os changesets. O rollback precisa ser definido manualmente. |

Padrão observado: migrations em YAML que referenciam SQL de alteração e de rollback.

Obrigatório: use o formato adotado pelas migrations existentes do projeto.

Padrões recomendados:

- Ao referenciar arquivos SQL, siga a forma de resolução de caminhos usada pelos changesets existentes, como caminho relativo ao arquivo de changelog.
- Quando o arquivo SQL contiver várias instruções, confirme a configuração de separação de instruções usada pelo projeto.
- Em SQL com blocos que contêm ponto e vírgula internos, como funções do PostgreSQL, ajuste o delimitador conforme a documentação do Liquibase, para que o bloco não seja dividido incorretamente.
- Indique o schema dos objetos quando o banco usa schemas por contexto e as migrations existentes qualificam os objetos dessa forma.

## Rollback

Obrigatório: inclua rollback nas novas migrations quando as migrations do projeto definem rollback.

Padrões recomendados:

- Escreva o rollback de forma que desfaça a alteração do changeset correspondente.
- Para alterações feitas por `sqlFile`, defina o rollback com o arquivo SQL correspondente, seguindo a forma usada pelo projeto. Alterações por SQL não têm rollback gerado automaticamente.
- Considere que o rollback de alterações que removem dados ou colunas não recupera os dados removidos. Quando a recuperação for necessária, registre como os dados serão preservados.
- Verifique o rollback no ambiente de desenvolvimento quando a migration alterar estruturas com dados relevantes.

A execução de rollback em bancos compartilhados ou de ambientes remotos depende de autorização explícita.

## Contextos e cargas por ambiente

Padrão observado: cargas de dados por ambiente usam contextos.

Os contextos são marcadores nos changesets que controlam sua execução conforme o filtro de contexto informado na execução.

Padrões recomendados:

- Marque cargas específicas de ambiente com o contexto usado pelo projeto para esse ambiente.
- Confirme que cada ambiente configura o filtro de contexto esperado.
- Use o atributo de contexto na forma aceita pela versão do Liquibase do projeto. Em algumas versões, a forma `contextFilter` foi usada no lugar de `context`.

Atenção: quando a execução não informa filtro de contexto, o Liquibase executa todos os changesets pendentes, inclusive os que possuem contexto. Cargas destinadas somente a ambientes de teste podem ser aplicadas em outros ambientes se o filtro não estiver configurado. Quando uma carga não puder ser aplicada sem o contexto correspondente, use a sintaxe que exige o contexto explicitamente, como o prefixo `@` no contexto, se a versão do projeto oferecer suporte, e confirme o comportamento na documentação da versão.

Abordagem a evitar: incluir dados pessoais reais, senhas ou credenciais em cargas de dados versionadas.

## Precondições

Precondições verificam o estado do banco antes da execução de um changeset ou do changelog.

Padrões recomendados:

- Use precondições quando a execução depender de um estado do banco que possa variar entre ambientes, como a existência de uma tabela criada fora das migrations, e o projeto adotar esse recurso.
- Defina o comportamento em caso de falha da precondição de acordo com a intenção: interromper a execução, ignorar o changeset ou marcá-lo como executado.
- Não use precondições para ocultar divergências entre ambientes que deveriam ser corrigidas.

## Configuração e execução

Padrões recomendados:

- Preserve a configuração do Liquibase da aplicação, incluindo o caminho do changelog mestre, os contextos, o schema das tabelas de controle e o usuário de conexão.
- Quando o Liquibase usa usuário próprio do banco, mantenha as permissões necessárias para as alterações de estrutura nesse usuário.
- Preserve a execução das migrations de tabelas de infraestrutura usadas pela aplicação, como tabelas de publicação de eventos, quando elas fizerem parte do changelog.
- Mantenha credenciais de conexão fora dos arquivos versionados.

Abordagens a evitar:

- habilitar opções que removem o esquema ou limpam checksums para contornar falhas, sem autorização;
- alterar manualmente a tabela `DATABASECHANGELOG` em ambientes compartilhados para resolver divergências;
- gerar o esquema pela ferramenta de mapeamento da aplicação, substituindo as migrations, quando o projeto controla o esquema pelo Liquibase.

## Falhas de execução

Padrões recomendados:

- Em divergência de checksum, identifique se um changeset já aplicado foi alterado. A correção recomendada é restaurar o conteúdo original e registrar a mudança desejada em um novo changeset.
- Em falha durante a execução, verifique quais alterações do changeset foram aplicadas antes de corrigir e executar novamente, principalmente quando o changeset contém comandos que não participam da mesma transação.
- Quando a execução informar que o banco está bloqueado por outra execução, verifique se existe execução em andamento antes de liberar o bloqueio. Não libere bloqueios em ambientes compartilhados sem autorização.

## Compatibilidade com a aplicação

Padrões recomendados:

- Mantenha o esquema coerente com o mapeamento da aplicação, incluindo nomes, tipos e obrigatoriedade das colunas.
- Quando a aplicação e o banco forem atualizados em momentos diferentes, planeje alterações compatíveis com a versão anterior da aplicação durante a transição, como adicionar colunas opcionais antes de torná-las obrigatórias.
- Ao remover ou renomear colunas usadas pela aplicação, verifique o código que as utiliza e a estratégia de transição.

## Diretrizes

### Obrigatórias

- Registre alterações de estrutura e cargas de dados nas migrations da aplicação responsável pelo banco.
- Siga a organização, o formato, os nomes e a presença de rollback das migrations do projeto.
- Preserve changesets já aplicados e registre mudanças posteriores em novos changesets.
- Inclua as novas migrations no changelog mestre correspondente.
- Não execute migrations, rollback ou alterações nas tabelas de controle em bancos compartilhados ou de ambientes remotos sem autorização.
- Não inclua dados pessoais reais, senhas ou credenciais em migrations versionadas.
- Aplique as novas migrations no ambiente de desenvolvimento e informe as validações que não foram executadas e o motivo.

### Recomendações

- Mantenha cada changeset com escopo pequeno e reversível.
- Verifique o efeito das migrations sobre dados existentes.
- Confirme a configuração de contextos de cada ambiente quando houver cargas específicas.

## Procedimento

1. Faça a inspeção inicial e identifique a aplicação responsável pelo esquema, o changelog mestre e as convenções das migrations.
2. Localize migrations semelhantes e siga seu formato.
3. Aplique a precedência das orientações quando houver divergência.
4. Escreva a nova migration com identificação, alterações e rollback conforme a convenção.
5. Defina contextos quando a migration for específica de ambiente.
6. Inclua a migration no changelog mestre na posição adequada.
7. Verifique o efeito sobre dados existentes e a coerência com o mapeamento da aplicação.
8. Aplique as migrations no ambiente de desenvolvimento e verifique o resultado.
9. Quando o projeto define rollback, verifique o rollback no ambiente de desenvolvimento se a alteração envolver estruturas com dados relevantes.
10. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de changeset em YAML que referencia arquivos SQL de alteração e de rollback:

```yaml
databaseChangeLog:
  - changeSet:
      id: 20260115-adiciona-coluna-observacao-cadastro
      author: equipe-backend
      changes:
        - sqlFile:
            path: sql/20260115-adiciona-coluna-observacao-cadastro.sql
            relativeToChangelogFile: true
      rollback:
        - sqlFile:
            path: sql/rollback/20260115-adiciona-coluna-observacao-cadastro.sql
            relativeToChangelogFile: true
```

Arquivo de alteração:

```sql
ALTER TABLE cadastro.tb_cadastro ADD COLUMN observacao varchar(500);
```

Arquivo de rollback:

```sql
ALTER TABLE cadastro.tb_cadastro DROP COLUMN observacao;
```

Exemplo fictício de inclusão no changelog mestre:

```yaml
databaseChangeLog:
  - include:
      file: db/changelog/cadastro/20260115-adiciona-coluna-observacao-cadastro.yaml
```

Exemplo fictício de carga de dados restrita ao ambiente de desenvolvimento, com contexto que exige indicação explícita:

```yaml
databaseChangeLog:
  - changeSet:
      id: 20260115-carga-cadastro-desenvolvimento
      author: equipe-backend
      context: "@desenvolvimento"
      changes:
        - sqlFile:
            path: sql/20260115-carga-cadastro-desenvolvimento.sql
            relativeToChangelogFile: true
```

Os nomes, caminhos e contextos são ilustrativos. Use as convenções do projeto e confirme o suporte à sintaxe de contexto na versão instalada. A carga deve conter somente dados fictícios.

## Validação

- As novas migrations foram aplicadas no ambiente de desenvolvimento sem erro.
- As migrations estão incluídas no changelog mestre do banco correspondente.
- Identificação, formato, nomes e rollback seguem as convenções do projeto.
- Changesets já aplicados permanecem inalterados e não há divergência de checksum.
- O rollback desfaz a alteração quando o projeto define rollback.
- Cargas específicas de ambiente usam os contextos previstos e não são aplicadas em ambientes indevidos.
- O esquema resultante é coerente com o mapeamento da aplicação.
- As migrations não contêm dados pessoais reais nem credenciais.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Tipos de dados, restrições e SQL do PostgreSQL | [postgresql](../postgresql/SKILL.md) |
| Modelagem de dados | [database-modeling](../database-modeling/SKILL.md) |
| Desempenho de consultas e índices | [database-performance](../database-performance/SKILL.md) |
| Persistência e entidades em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Migrations de ORM em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Documentação do Liquibase](https://docs.liquibase.com/)
- [Changesets](https://docs.liquibase.com/concepts/changelogs/changeset.html)
- [Contextos](https://docs.liquibase.com/concepts/changelogs/attributes/contexts.html)
- [Alteração sqlFile](https://docs.liquibase.com/change-types/sql-file.html)
- [Rollback](https://docs.liquibase.com/concepts/changelogs/rollback.html)
- [Precondições](https://docs.liquibase.com/concepts/changelogs/preconditions.html)
- [PostgreSQL](../postgresql/SKILL.md)
- [Persistência e migrations no Java e Spring Boot](../../backend/java-springboot/references/persistencia-e-migrations.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
