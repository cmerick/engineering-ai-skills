---
name: postgresql
description: Orienta a implementação, a manutenção e a revisão de estruturas e consultas em bancos PostgreSQL. Utilize ao criar ou alterar tabelas, colunas, tipos de dados, identificadores, schemas, restrições de integridade, chaves estrangeiras, sequências, consultas SQL, inserções, atualizações, transações, controle de concorrência, funções, extensões, permissões de acesso ao banco ou tratamento de erros do PostgreSQL.
---

# PostgreSQL

## Objetivo

Implementar e manter estruturas e consultas em PostgreSQL de forma consistente com a versão, a organização e as convenções do banco usado pelo projeto.

Esta Skill trata dos recursos do PostgreSQL usados na definição de estruturas e na escrita de consultas. A ferramenta de migração, a modelagem de dados e o desempenho de consultas pertencem às Skills indicadas em [Limites com outras Skills](#limites-com-outras-skills).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou alteração de tabelas, colunas e tipos de dados.
- Definição de identificadores, valores padrão e geração de chaves.
- Criação de schemas e organização de objetos entre schemas.
- Definição de chaves primárias, chaves estrangeiras, restrições de unicidade, obrigatoriedade e verificação.
- Escrita ou alteração de consultas SQL, inserções, atualizações e exclusões.
- Uso de sequências, funções e extensões do PostgreSQL.
- Delimitação de transações e tratamento de concorrência no banco.
- Tratamento de erros do PostgreSQL, como violação de unicidade.
- Definição de permissões de usuários do banco, quando fizer parte da tarefa.
- Revisão de scripts SQL e de divergências entre o esquema e o mapeamento da aplicação.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique a versão do PostgreSQL usada pelo projeto. Recursos como `uuidv7()` dependem da versão.
2. Identifique a organização do banco: banco acessado por uma aplicação, várias fontes de dados separadas por finalidade ou um banco com schema por contexto.
3. Identifique a aplicação responsável pela evolução do esquema e a ferramenta de migração usada por ela.
4. Localize tabelas semelhantes e observe nomes, prefixos, tipos de identificador, tipos de colunas, restrições e schema.
5. Verifique como a aplicação acessa o banco: ORM, JDBC ou outro cliente, e como os tipos são mapeados.
6. Identifique as extensões instaladas e usadas pelas consultas, como `unaccent`.
7. Verifique os usuários do banco e as permissões usadas pela aplicação e pela ferramenta de migração.
8. Identifique como validar as alterações no ambiente de desenvolvimento.

Preserve as convenções do banco alterado. Não execute alterações em bancos compartilhados ou de ambientes remotos sem autorização.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no banco alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver perda de dados, integridade, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o banco em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Organização e nomes

Padrões observados:

| Organização | Descrição |
| --- | --- |
| Banco acessado pela API | A API de negócio acessa o PostgreSQL. |
| Várias fontes de dados | A aplicação configura mais de uma fonte PostgreSQL, separadas por finalidade. |
| Um banco com schema por contexto | Um PostgreSQL contém um schema para cada contexto. Referências entre contextos podem ser armazenadas como identificadores. |

Convenções observadas:

- tabelas com prefixo convencional, como `tb_`;
- colunas em snake_case;
- colunas de data com prefixo, como `dt_criacao`.

Obrigatório:

- Siga a convenção de nomes de schemas, tabelas, colunas, restrições e índices do banco alterado.
- Preserve os nomes de tabelas e colunas existentes, salvo quando a renomeação fizer parte da solicitação.
- Qualifique os objetos com o schema quando o banco usa schemas por contexto e a consulta ou a migration precisar indicar o schema.

Identificadores sem aspas são convertidos para minúsculas pelo PostgreSQL. Identificadores entre aspas preservam maiúsculas e minúsculas e passam a exigir aspas em todos os usos. Padrão recomendado: use nomes em minúsculas, sem aspas, seguindo a convenção do banco.

## Tipos de dados

Padrões recomendados:

| Necessidade | Tipo recomendado | Observação |
| --- | --- | --- |
| Texto de tamanho variável | `varchar(n)` ou `text` | Use o limite de tamanho quando a regra definir limite, coerente com a validação da aplicação. |
| Código curto de tamanho fixo | `char(n)` | Padrão observado para enums persistidos como código curto, como `CHAR(1)`. |
| Número inteiro | `smallint`, `integer` ou `bigint` | Escolha conforme a faixa de valores esperada. |
| Valor monetário ou decimal exato | `numeric(precisão, escala)` | Os tipos `real` e `double precision` são inexatos e não são adequados para valores que exigem exatidão. |
| Valor lógico | `boolean` | |
| Identificador UUID | `uuid` | |
| Data sem horário | `date` | |
| Data e horário de um instante | `timestamptz` | Armazena o instante e converte a entrada conforme o fuso da sessão. |
| Data e horário sem referência de fuso | `timestamp` | Use quando o valor representar horário local sem instante associado e a convenção do projeto adotar esse tipo. |
| Dados estruturados | `jsonb` | Use quando a estrutura variável justificar e o projeto adotar esse tipo. |

Padrões recomendados:

- Use tipos coerentes com o mapeamento da aplicação. Entidades que usam `OffsetDateTime` correspondem a colunas com fuso horário.
- Mantenha a precisão e a escala de colunas `numeric` coerentes com a regra de negócio e com o tipo usado na aplicação.
- Defina `NOT NULL` nas colunas obrigatórias e mantenha essa obrigatoriedade coerente com o mapeamento da aplicação.
- Use valores padrão no banco quando a convenção das tabelas semelhantes os utilizar.

## Identificadores

Padrões observados:

| Forma | Contexto |
| --- | --- |
| UUID gerado pela aplicação | Entidades de negócio cujo identificador é gerado antes da gravação. |
| UUID v7 gerado pelo banco | Colunas com `DEFAULT uuidv7()`. |
| UUID v7 gerado pelo framework de persistência | Entidades que geram o identificador na aplicação. |
| Identificador numérico com sequência ou identidade | Tabelas de referência ou tabelas com sequência própria. |

Obrigatório: siga o tipo e a forma de geração do identificador usados pelas tabelas semelhantes.

A função `uuidv7()` gera UUID versão 7, ordenado pelo tempo, e está disponível nativamente a partir do PostgreSQL 18. `gen_random_uuid()` gera UUID versão 4. Antes de usar `uuidv7()` como padrão, confirme que a versão do banco em todos os ambientes oferece essa função.

Para identificadores numéricos gerados pelo banco, as colunas de identidade, declaradas com `GENERATED ... AS IDENTITY`, seguem o padrão SQL. Os tipos `serial` são uma forma específica do PostgreSQL baseada em sequência. Use a forma adotada pelo banco.

Sequências podem apresentar lacunas, porque um valor obtido permanece consumido mesmo quando a transação é desfeita. Não dependa de sequências sem lacunas para numeração que precise ser contínua.

## Restrições de integridade

Padrões recomendados:

- Defina chave primária em cada tabela.
- Defina chave estrangeira para relacionamentos dentro do mesmo contexto quando a integridade referencial for exigida pela regra e pelas tabelas semelhantes.
- Defina a ação de exclusão e atualização da chave estrangeira, como `ON DELETE`, conforme a regra do relacionamento.
- Defina restrição de unicidade quando a regra exigir que um valor ou combinação de valores não se repita.
- Use restrição `CHECK` para limitar valores aceitos quando a regra puder ser garantida no banco e as tabelas semelhantes adotarem essa forma.

A declaração de uma chave estrangeira não cria índice nas colunas que fazem a referência. Avalie criar esse índice quando consultas ou exclusões na tabela referenciada precisarem localizar as linhas dependentes. Os critérios de criação de índices pertencem à Skill [database-performance](../database-performance/SKILL.md).

Em restrições de unicidade, por padrão, valores nulos não são considerados iguais entre si. Assim, várias linhas com valor nulo podem coexistir em uma coluna única. Quando valores nulos precisarem ser tratados como iguais, use `UNIQUE NULLS NOT DISTINCT`, disponível a partir do PostgreSQL 15, se a versão do banco oferecer esse recurso.

Com inativação lógica, uma restrição de unicidade sobre todas as linhas também impede reutilizar o valor de um registro inativo. Quando a regra permitir essa reutilização, avalie um índice único parcial restrito aos registros ativos, seguindo a convenção do projeto.

Ponto de revisão: coluna que armazena identificador de relacionamento sem chave estrangeira, quando a integridade referencial é esperada para esse relacionamento. Referências a registros de outro contexto armazenadas como identificador, sem chave estrangeira, são um padrão observado em bancos com schema por contexto.

## Consultas SQL

Obrigatório:

- Use consultas parametrizadas para valores recebidos da aplicação ou do usuário. Não monte SQL concatenando esses valores.
- Quando nomes de tabelas, colunas ou ordenação precisarem variar conforme a entrada, restrinja os nomes aceitos a uma lista definida, porque parâmetros não substituem identificadores.
- Inclua condição `WHERE` em `UPDATE` e `DELETE`, salvo quando a alteração de todas as linhas fizer parte da intenção e estiver confirmada.

Padrões recomendados:

- Liste as colunas necessárias na consulta, em vez de usar `SELECT *`, quando o resultado for usado pela aplicação.
- Use junções explícitas com `JOIN ... ON`.
- Considere o comportamento de valores nulos em comparações. A comparação com `NULL` usa `IS NULL` ou `IS NOT NULL`.
- Em buscas sem diferenciar acentuação, use a função adotada pelo projeto, como `unaccent`, e confirme que a extensão correspondente está instalada.
- Use `INSERT ... ON CONFLICT` para inserir ou atualizar conforme a existência de conflito de unicidade, quando esse comportamento atender à regra e o projeto adotar essa forma.
- Use `RETURNING` para obter valores gerados pelo banco na mesma instrução, quando o cliente de acesso oferecer suporte.
- Para paginação, use ordenação estável e limite o número de linhas retornadas.

## Transações e concorrência

O nível de isolamento padrão do PostgreSQL é Read Committed. Nesse nível, cada comando vê os dados confirmados antes do início do comando, e dois comandos da mesma transação podem ver dados diferentes quando outra transação confirma alterações entre eles.

Padrões recomendados:

- Reúna em uma transação as gravações que precisam ser confirmadas ou desfeitas juntas.
- Mantenha as transações curtas e evite chamadas a sistemas externos enquanto a transação estiver aberta.
- Garanta unicidade com restrição no banco, além da verificação prévia na aplicação, porque verificações concorrentes podem passar ao mesmo tempo.
- Para atualizações que dependem do valor lido, como alteração de saldo, use atualização atômica na própria instrução, bloqueio da linha com `SELECT ... FOR UPDATE` ou controle otimista por coluna de versão, conforme o mecanismo adotado pelo projeto.
- Gere números sequenciais de negócio por mecanismo que preserve unicidade sob concorrência, como sequência do banco. Evite calcular o próximo número pela contagem de registros.
- Nos níveis Repeatable Read e Serializable, prepare a aplicação para repetir transações que falharem por conflito de serialização, identificado pelo estado SQL `40001`.
- Ao bloquear várias linhas, adquira os bloqueios em ordem consistente entre as operações, para reduzir a ocorrência de impasses.

Não altere o nível de isolamento padrão da aplicação sem necessidade comprovada e sem confirmação.

## Erros do PostgreSQL

Padrões recomendados:

- Identifique erros pelo código de estado SQL, que é estável, em vez do texto da mensagem.
- Trate a violação de unicidade, estado SQL `23505`, como conflito quando essa situação for previsível, com o status e a mensagem definidos pelo contrato de erros do projeto.
- Trate violações de chave estrangeira, estado SQL `23503`, e de obrigatoriedade, estado SQL `23502`, conforme o contrato de erros quando essas situações puderem ocorrer por entrada do cliente.
- Não devolva ao cliente mensagens de erro do banco que revelem nomes de tabelas, restrições ou detalhes internos, salvo quando o contrato definir mensagem associada à restrição.

## Funções e extensões

Padrões recomendados:

- Use funções e extensões já adotadas pelo banco.
- Registre a criação de extensões na ferramenta de migração do projeto quando novas extensões forem necessárias, e confirme que o usuário de migração tem permissão para criá-las.
- Antes de introduzir uma extensão, confirme que ela está disponível nos ambientes em que o banco é executado.

## Permissões e segurança

Padrões recomendados:

- Conceda aos usuários da aplicação somente as permissões necessárias às operações que executam.
- Quando o projeto separa o usuário da aplicação do usuário da ferramenta de migração, preserve essa separação.
- Mantenha senhas de conexão fora dos arquivos versionados, usando variáveis de ambiente ou o mecanismo de segredos adotado.
- Restrinja o acesso a tabelas com dados sensíveis conforme as permissões definidas pelo projeto.

## Alterações de estrutura e dados

Obrigatório:

- Registre alterações de estrutura e cargas de dados na ferramenta de migração usada pela aplicação responsável pelo banco.
- Preserve migrations já aplicadas e registre mudanças posteriores em novas migrations.
- Não execute comandos que removam tabelas, colunas ou dados em bancos compartilhados ou de ambientes remotos sem autorização explícita.
- Antes de alterar o tipo de uma coluna, remover uma coluna ou adicionar restrição a uma tabela com dados, verifique os dados existentes e a compatibilidade com a aplicação.

Padrões recomendados:

- Ao adicionar coluna obrigatória a uma tabela com dados, defina como as linhas existentes receberão valor, por exemplo com valor padrão ou preenchimento antes de aplicar `NOT NULL`.
- Planeje alterações em tabelas grandes considerando o bloqueio que a operação aplica durante a execução.

## Diretrizes

### Obrigatórias

- Siga a versão, a organização e as convenções de nomes do banco alterado.
- Use consultas parametrizadas para valores recebidos.
- Inclua condição em atualizações e exclusões que não devam afetar todas as linhas.
- Mantenha no banco as restrições de integridade exigidas pelas regras.
- Registre alterações de estrutura na ferramenta de migração do projeto.
- Não execute alterações destrutivas em bancos compartilhados ou remotos sem autorização.
- Mantenha credenciais de conexão fora dos arquivos versionados.
- Valide as alterações no ambiente de desenvolvimento e informe as validações que não foram executadas e o motivo.

### Recomendações

- Use tipos de dados adequados à natureza do valor, com `numeric` para valores que exigem exatidão.
- Mantenha a obrigatoriedade das colunas coerente com o mapeamento da aplicação.
- Trate erros previsíveis do banco pelo código de estado SQL.

## Procedimento

1. Faça a inspeção inicial e identifique a versão, a organização e as convenções do banco.
2. Localize tabelas e consultas semelhantes e siga suas convenções.
3. Aplique a precedência das orientações quando houver divergência.
4. Defina tipos, identificadores, obrigatoriedade e restrições.
5. Escreva as consultas com parâmetros e com as condições necessárias.
6. Defina o limite das transações e o tratamento de concorrência quando a operação envolver gravações relacionadas ou concorrentes.
7. Registre as alterações na ferramenta de migração do projeto.
8. Aplique as alterações no ambiente de desenvolvimento e verifique o resultado, incluindo dados existentes.
9. Verifique a coerência entre o esquema e o mapeamento da aplicação.
10. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de tabela com identificador UUID v7 gerado pelo banco, em PostgreSQL 18 ou posterior:

```sql
CREATE TABLE cadastro.tb_cadastro (
    id uuid PRIMARY KEY DEFAULT uuidv7(),
    nome varchar(120) NOT NULL,
    documento varchar(14) NOT NULL,
    status char(1) NOT NULL DEFAULT 'A',
    versao integer NOT NULL DEFAULT 0,
    dt_criacao timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT uk_tb_cadastro_documento UNIQUE (documento)
);
```

Os nomes de schema, tabela e restrição são ilustrativos. Use a convenção do banco alterado.

Exemplo fictício de inserção com conflito tratado e retorno do identificador gerado:

```sql
INSERT INTO cadastro.tb_cadastro (nome, documento)
VALUES ($1, $2)
ON CONFLICT ON CONSTRAINT uk_tb_cadastro_documento DO NOTHING
RETURNING id;
```

`$1` e `$2` representam parâmetros enviados pelo cliente de acesso. Use a sintaxe de parâmetros do cliente adotado pela aplicação. Quando nenhum registro for inserido por causa do conflito, `RETURNING` não devolve linha, e a aplicação precisa tratar esse resultado conforme a regra.

Exemplo fictício de atualização atômica que depende do valor atual:

```sql
UPDATE cadastro.tb_saldo
SET valor = valor - $1,
    versao = versao + 1
WHERE id = $2
  AND valor >= $1;
```

Quando nenhuma linha for atualizada, a condição de saldo não foi atendida ou o registro não existe.

## Validação

- As alterações foram aplicadas no ambiente de desenvolvimento pela ferramenta de migração do projeto.
- Nomes, tipos, identificadores e restrições seguem as convenções do banco.
- A obrigatoriedade das colunas é coerente com o mapeamento da aplicação.
- As restrições de unicidade e de chave estrangeira exigidas pelas regras existem no banco.
- As consultas usam parâmetros para valores recebidos.
- Atualizações e exclusões afetam somente as linhas previstas.
- Os dados existentes permanecem válidos depois das alterações de estrutura.
- Nenhuma credencial de conexão foi incluída em arquivos versionados.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Migrations com Liquibase | [liquibase](../liquibase/SKILL.md) |
| Modelagem de dados | [database-modeling](../database-modeling/SKILL.md) |
| Desempenho de consultas e índices | [database-performance](../database-performance/SKILL.md) |
| Persistência em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Persistência em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Documentação do PostgreSQL](https://www.postgresql.org/docs/current/)
- [Tipos de dados](https://www.postgresql.org/docs/current/datatype.html)
- [Funções de UUID](https://www.postgresql.org/docs/current/functions-uuid.html)
- [Restrições](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [Isolamento de transações](https://www.postgresql.org/docs/current/transaction-iso.html)
- [Códigos de erro do PostgreSQL](https://www.postgresql.org/docs/current/errcodes-appendix.html)
- [INSERT com ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
- [Persistência e migrations no Java e Spring Boot](../../backend/java-springboot/references/persistencia-e-migrations.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
