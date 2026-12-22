---
name: database-performance
description: Orienta a análise, a melhoria e a revisão do desempenho de consultas e operações em bancos de dados relacionais, com foco em PostgreSQL. Utilize ao investigar consultas lentas, analisar planos de execução com EXPLAIN, criar ou revisar índices, corrigir consultas N+1, otimizar listagens e paginação, ajustar carregamento de dados pelo ORM, processar grandes volumes em lote, avaliar bloqueios e transações longas ou revisar o impacto de alterações no desempenho do banco.
---

# Desempenho de banco de dados

## Objetivo

Analisar e melhorar o desempenho de consultas e operações no banco de dados com base em evidências, preservando a correção dos resultados, a integridade dos dados e os contratos existentes.

Esta Skill trata da análise de planos de execução, dos índices, do padrão de acesso da aplicação e do volume de dados processado. Os recursos SQL e as estruturas do PostgreSQL pertencem à Skill [PostgreSQL](../postgresql/SKILL.md), e as decisões de modelagem pertencem à Skill [Modelagem de banco de dados](../database-modeling/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Investigação de consultas, endpoints, telas ou processamentos lentos que dependem do banco.
- Análise de planos de execução com `EXPLAIN`.
- Criação, alteração ou remoção de índices.
- Correção de consultas executadas repetidamente para cada item de uma lista, conhecidas como consultas N+1.
- Otimização de listagens, filtros, ordenação e paginação.
- Ajuste do carregamento de relacionamentos pelo ORM.
- Processamento de grandes volumes de dados em lote.
- Avaliação de bloqueios, transações longas e contenção.
- Revisão do impacto de alterações de consulta ou de estrutura no desempenho.

## Pré-requisitos e contexto

Antes de alterar:

1. Identifique o problema de desempenho observado e o comportamento esperado, como tempo de resposta, volume processado ou consumo de recursos.
2. Identifique o banco de dados e sua versão.
3. Identifique a consulta ou a operação envolvida e como a aplicação a executa, por ORM, consulta nativa ou JDBC.
4. Verifique o volume de dados das tabelas envolvidas e a distribuição dos valores usados nos filtros, quando possível.
5. Verifique os índices existentes nas tabelas envolvidas.
6. Obtenha o plano de execução da consulta no ambiente adequado à análise.
7. Verifique o contrato da operação, incluindo paginação e formato da resposta, que limita as mudanças possíveis.
8. Identifique a ferramenta de migração usada para registrar alterações de índices.

Faça alterações de desempenho com base em medições. Preserve o resultado e o contrato da consulta.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no banco alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver alteração de contrato, integridade dos dados, execução em ambientes compartilhados ou mudança de configuração do servidor, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o contexto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Análise baseada em medições

Padrões recomendados:

- Reproduza o problema com a consulta e os parâmetros que o causam.
- Compare o plano de execução e o tempo antes e depois da alteração.
- Use volume e distribuição de dados representativos. Um plano obtido com poucos registros pode diferir do plano usado com o volume real.
- Considere o custo total da operação na aplicação, incluindo o número de consultas executadas, e não somente o tempo de uma consulta isolada.
- Registre as medições realizadas e os resultados obtidos.

Abordagem a evitar: criar índices ou reescrever consultas sem identificar a causa do problema de desempenho.

## Planos de execução

No PostgreSQL, `EXPLAIN` mostra o plano escolhido para a consulta, com estimativas de custo e de linhas. `EXPLAIN ANALYZE` executa a consulta e acrescenta os tempos e as quantidades de linhas reais. `EXPLAIN (ANALYZE, BUFFERS)` acrescenta informações sobre leitura de páginas.

Obrigatório: `EXPLAIN ANALYZE` executa a instrução analisada. Para instruções que alteram dados, como `INSERT`, `UPDATE` e `DELETE`, execute a análise dentro de uma transação desfeita ao final, e somente em ambiente em que essa execução seja permitida. Não execute essa análise em bancos compartilhados ou de ambientes remotos sem autorização.

Padrões recomendados ao ler o plano:

- Compare as linhas estimadas com as linhas reais. Diferenças grandes podem indicar estatísticas desatualizadas.
- Observe leituras sequenciais em tabelas grandes quando a consulta retorna poucas linhas.
- Observe o número de linhas removidas por filtro, que indica trabalho realizado sobre linhas descartadas.
- Observe ordenações e operações que usam disco.
- Observe junções executadas repetidamente para cada linha externa.
- Considere que a leitura sequencial pode ser a escolha adequada quando a consulta precisa de grande parte da tabela.

## Índices

Padrões recomendados:

- Crie índices para as colunas usadas em filtros, junções e ordenações de consultas frequentes, quando o plano indicar benefício.
- Avalie índice nas colunas de chave estrangeira quando consultas ou exclusões na tabela referenciada precisarem localizar as linhas dependentes. A declaração da chave estrangeira não cria esse índice no PostgreSQL.
- Em índice B-tree com várias colunas, coloque primeiro as colunas usadas com igualdade nos filtros, porque o índice é mais eficiente quando há condições sobre as colunas iniciais.
- Use índices com várias colunas com moderação. Índices de uma coluna costumam atender à maioria dos casos.
- Use índice parcial quando as consultas frequentes acessarem somente um subconjunto das linhas, como registros ativos. A condição da consulta precisa corresponder ao predicado do índice para que ele seja usado.
- Use índice sobre expressão quando a consulta filtrar pelo resultado de uma função aplicada à coluna, como `lower(nome)`. A expressão do índice precisa corresponder à expressão usada na consulta, e as funções usadas na expressão do índice precisam ser imutáveis.
- Escolha o tipo de índice adequado ao tipo de dado e ao operador usado, seguindo a documentação do PostgreSQL.

Custos dos índices:

- Índices ocupam espaço e aumentam o custo de inserções, atualizações e exclusões.
- Índices duplicados ou redundantes aumentam esse custo sem benefício proporcional.
- Antes de remover um índice, verifique as consultas e restrições que dependem dele. Índices que sustentam chaves primárias e restrições de unicidade não devem ser removidos sem substituir a garantia de integridade.

Criação em tabelas em uso:

- A criação normal de índice bloqueia escritas na tabela durante a construção.
- `CREATE INDEX CONCURRENTLY` permite que as escritas continuem durante a construção, com maior tempo total e maior carga. Esse comando não pode ser executado dentro de um bloco de transação.
- Se a criação concorrente falhar, pode restar um índice inválido, que não é usado nas consultas e continua gerando custo de atualização. Verifique esse estado e trate o índice inválido conforme a documentação do PostgreSQL.
- Quando a ferramenta de migração executar cada alteração dentro de transação, configure a migration de criação concorrente para executar fora de transação, seguindo o recurso da ferramenta e a convenção do projeto.
- Registre a criação e a remoção de índices na ferramenta de migração do projeto.

A criação de índices em bancos compartilhados ou de ambientes remotos depende do processo de implantação do projeto e de autorização.

## Escrita das consultas

Padrões recomendados:

- Selecione somente as colunas necessárias ao resultado.
- Aplique filtros no banco, em vez de carregar os registros e filtrá-los na aplicação.
- Evite aplicar funções sobre a coluna filtrada quando isso impedir o uso de um índice existente, salvo quando houver índice sobre a mesma expressão.
- Evite conversões implícitas de tipo entre a coluna e o valor comparado quando elas impedirem o uso do índice.
- Em buscas com `LIKE`, considere que padrões iniciados por curinga, como `'%texto%'`, normalmente não usam índice B-tree comum. Avalie alternativas adequadas ao requisito de busca quando o volume justificar.
- Evite `DISTINCT` usado para remover duplicidades causadas por junções que poderiam ser escritas de outra forma, como com `EXISTS`.
- Evite consultas que retornam mais linhas do que o consumidor utiliza.

Preserve o resultado da consulta ao reescrevê-la. Verifique casos com valores nulos, duplicidades e ordenação.

## Consultas N+1

Abordagem a evitar: consultar dados relacionados individualmente para cada item de uma lista. O número de consultas cresce com o tamanho da lista.

Padrão recomendado: carregue os dados relacionados de uma lista em consultas agrupadas, por exemplo com filtro pelos identificadores da lista, ou pelo carregamento definido na própria consulta.

No acesso por ORM:

- Verifique se o acesso a relacionamentos carregados sob demanda durante a montagem da resposta gera consultas adicionais.
- Use o mecanismo de carregamento conjunto oferecido pelo ORM, como junção na consulta ou carregamento em lote, conforme a convenção do projeto.
- Ao carregar várias coleções em uma única consulta, verifique se a combinação dos relacionamentos multiplica as linhas retornadas.
- Ponto de revisão: sessão de persistência aberta durante a montagem da resposta, que permite consultas adicionais nesse momento.

## Listagens e paginação

Padrão observado: listagens podem devolver coleções completas filtradas, sem paginação.

Padrões recomendados:

- Avalie paginação em listagens novas que possam crescer sem limite conhecido, quando o contrato permitir.
- Preserve o contrato de listagens existentes que devolvem coleções completas, salvo quando a alteração do contrato fizer parte da solicitação.
- Use ordenação estável na paginação, incluindo uma coluna única como critério de desempate.
- Considere que a paginação por deslocamento, com `OFFSET`, precisa percorrer as linhas anteriores à página solicitada, e o custo aumenta em páginas distantes. Para volumes grandes e navegação sequencial, avalie paginação por chave, baseada no último valor lido, quando o contrato permitir.
- Considere o custo da consulta de contagem total usada em respostas paginadas quando o volume for grande.

## Processamento em lote

Padrões recomendados:

- Leia e grave grandes volumes em lotes de tamanho controlado, em vez de carregar todos os registros de uma vez ou gravar um registro por comando quando o mecanismo permitir gravação em lote.
- Delimite as transações de forma que cada lote seja confirmado sem manter transações abertas durante todo o processamento, quando a regra permitir confirmação parcial.
- Evite manter bloqueios durante processamento longo ou chamadas externas.
- Em cargas que substituem dados, siga a estratégia adotada pelo processamento existente, como carga em tabela auxiliar e troca de tabelas.

## Concorrência, bloqueios e manutenção

Padrões recomendados:

- Mantenha as transações curtas para reduzir o tempo de retenção de bloqueios.
- Investigue bloqueios quando operações aguardarem umas pelas outras, usando as visões de atividade e de bloqueios do PostgreSQL no ambiente autorizado.
- Considere que estatísticas desatualizadas podem levar a planos inadequados. O PostgreSQL atualiza estatísticas automaticamente pela manutenção periódica; alterações manuais nessa manutenção ou na configuração do servidor dependem de autorização.
- Avalie o impacto de alterações de estrutura em tabelas grandes, considerando os bloqueios aplicados durante a alteração.

## Conexões

Padrões recomendados:

- Preserve a configuração do conjunto de conexões da aplicação.
- Garanta que conexões e recursos de consulta sejam liberados após o uso, seguindo o mecanismo do cliente de acesso.
- Não aumente o número de conexões para compensar consultas lentas sem analisar a causa.

## Diretrizes

### Obrigatórias

- Baseie alterações de desempenho em medições do problema observado.
- Preserve o resultado e o contrato das consultas alteradas.
- Não execute `EXPLAIN ANALYZE` sobre instruções que alteram dados fora de transação desfeita ao final, nem em ambientes compartilhados sem autorização.
- Registre alterações de índices na ferramenta de migração do projeto.
- Não altere configurações do servidor de banco nem execute manutenção manual em ambientes compartilhados sem autorização.
- Informe as medições realizadas e as validações que não foram executadas, com o motivo.

### Recomendações

- Corrija consultas N+1 com carregamento agrupado.
- Crie índices conforme os filtros, junções e ordenações das consultas frequentes e considere o custo nas escritas.
- Evite índices redundantes.
- Aplique filtros e paginação no banco.

## Procedimento

1. Identifique o problema de desempenho e o comportamento esperado.
2. Localize as consultas e operações envolvidas e o volume de dados.
3. Obtenha o plano de execução e o número de consultas executadas pela operação.
4. Identifique a causa, como ausência de índice, consulta inadequada, consultas repetidas ou volume retornado.
5. Defina a alteração e verifique o impacto sobre o resultado, o contrato e as escritas.
6. Registre alterações de índices na ferramenta de migração.
7. Aplique a alteração no ambiente de desenvolvimento.
8. Compare o plano e o tempo antes e depois, e confirme que o resultado permanece correto.
9. Informe o que foi alterado, as medições e as pendências.

## Exemplos

Exemplo fictício de análise do plano de uma consulta:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, nome
FROM cadastro.tb_cadastro
WHERE documento = '00000000000000'
  AND status = 'A';
```

Exemplo fictício de índice parcial para consultas que consideram somente registros ativos:

```sql
CREATE INDEX idx_tb_cadastro_documento_ativo
    ON cadastro.tb_cadastro (documento)
    WHERE status = 'A';
```

O índice pode ser usado por consultas cuja condição implique `status = 'A'`.

Exemplo fictício de carregamento agrupado para evitar consultas por item:

```sql
SELECT cadastro_id, email
FROM cadastro.tb_contato
WHERE cadastro_id = ANY ($1);
```

`$1` representa a lista de identificadores dos cadastros retornados pela consulta principal. A aplicação associa os contatos aos cadastros pelo identificador.

Os nomes e valores são ilustrativos. Use as convenções do banco alterado.

## Validação

- O plano de execução e o tempo foram comparados antes e depois da alteração, com dados representativos.
- O resultado da consulta permanece igual ao anterior, incluindo casos com valores nulos e ordenação.
- O contrato da operação foi preservado.
- A operação deixou de executar consultas repetidas para cada item, quando esse era o problema.
- Os índices criados são usados pelas consultas previstas, conforme o plano.
- As alterações de índices estão registradas na ferramenta de migração.
- Nenhuma análise ou alteração foi executada em ambiente compartilhado sem autorização.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Tipos de dados, restrições, SQL e transações do PostgreSQL | [postgresql](../postgresql/SKILL.md) |
| Registro de alterações em migrations | [liquibase](../liquibase/SKILL.md) |
| Modelagem de dados e desnormalização | [database-modeling](../database-modeling/SKILL.md) |
| Consultas e persistência em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Persistência em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |
| Contrato de paginação das APIs | [rest-api-design](../../backend/rest-api-design/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [PostgreSQL: uso de EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL: índices](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL: índices com várias colunas](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [PostgreSQL: índices parciais](https://www.postgresql.org/docs/current/indexes-partial.html)
- [PostgreSQL: índices sobre expressões](https://www.postgresql.org/docs/current/indexes-expressional.html)
- [PostgreSQL: CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
- [PostgreSQL: manutenção periódica](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL](../postgresql/SKILL.md)
- [Modelagem de banco de dados](../database-modeling/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
