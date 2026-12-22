---
name: database-modeling
description: Orienta a modelagem de dados e a revisão de modelos de bancos relacionais. Utilize ao identificar entidades e atributos, definir chaves primárias e naturais, modelar relacionamentos e cardinalidades, criar tabelas associativas, avaliar normalização e desnormalização, separar dados por schema ou contexto, representar status e inativação lógica, registrar histórico e auditoria, tratar dados sensíveis ou evoluir um modelo existente.
---

# Modelagem de banco de dados

## Objetivo

Modelar dados de bancos relacionais de forma que a estrutura represente as regras do domínio, preserve a integridade e siga as convenções do modelo existente no projeto.

Esta Skill trata das decisões de modelagem: entidades, atributos, chaves, relacionamentos, normalização, ciclo de vida dos registros e evolução do modelo. Os recursos específicos do PostgreSQL pertencem à Skill [PostgreSQL](../postgresql/SKILL.md), e o registro das alterações em migrations pertence à Skill [Liquibase](../liquibase/SKILL.md) quando o projeto usa essa ferramenta.

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Modelagem de dados de um novo sistema, módulo ou funcionalidade.
- Inclusão de novas entidades ou atributos em um modelo existente.
- Definição de chaves primárias, chaves naturais e restrições de unicidade.
- Modelagem de relacionamentos um para um, um para muitos e muitos para muitos.
- Avaliação de normalização, redundância e desnormalização.
- Separação dos dados por schema, contexto ou fonte de dados.
- Representação de status, inativação lógica e exclusão de registros.
- Registro de histórico, auditoria e controle de concorrência.
- Tratamento de dados pessoais e sensíveis no modelo.
- Revisão de modelos quanto a integridade, consistência e aderência às regras.
- Evolução de modelos com dados existentes.

## Pré-requisitos e contexto

Antes de modelar:

1. Levante as regras do domínio que o modelo precisa representar, incluindo obrigatoriedade, unicidade, cardinalidade e ciclo de vida dos registros.
2. Identifique o banco de dados e sua versão.
3. Identifique a organização do banco: um banco por aplicação, várias fontes de dados ou um banco com schema por contexto.
4. Localize tabelas existentes relacionadas e observe nomes, tipos de chave, relacionamentos, colunas de status, auditoria e controle de versão.
5. Identifique como a aplicação mapeia as tabelas e os relacionamentos.
6. Identifique os dados existentes que serão afetados por alterações no modelo.
7. Identifique dados pessoais e sensíveis envolvidos e as regras de retenção aplicáveis.
8. Identifique a ferramenta de migração usada pelo projeto.

Preserve as convenções do modelo existente. Quando a modelagem representar uma decisão estrutural relevante, apresente-a e obtenha validação antes de implementar o banco.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no modelo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver perda de dados, integridade, dados sensíveis ou mudança estrutural relevante do modelo, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o modelo em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Entidades e atributos

Padrões recomendados:

- Represente cada conceito do domínio com identidade própria em uma tabela própria.
- Defina cada atributo na tabela do conceito a que ele pertence.
- Use nomes que expressem o significado do conceito, seguindo a convenção de nomes do modelo, como prefixo de tabela e colunas em snake_case.
- Defina a obrigatoriedade de cada atributo conforme a regra do domínio.
- Escolha o tipo de cada atributo conforme a natureza do valor, seguindo a Skill [PostgreSQL](../postgresql/SKILL.md) quando o banco for PostgreSQL.
- Armazene cada informação em um único formato. Quando um valor puder ser calculado a partir de outros, armazene o valor calculado somente quando houver necessidade justificada, como desempenho ou preservação de valor histórico.

Abordagens a evitar:

- armazenar vários valores em uma única coluna, como listas separadas por vírgula, quando esses valores precisarem ser consultados, relacionados ou validados individualmente;
- usar a mesma coluna para informações com significados diferentes conforme o tipo do registro, quando isso dificultar a integridade e a consulta;
- criar colunas repetidas para uma quantidade variável de itens, como `telefone_1`, `telefone_2` e `telefone_3`, quando a quantidade puder variar.

Listas armazenadas como texto separado por vírgulas podem existir em modelos existentes. Ao alterar esses modelos, preserve o formato usado, salvo quando a mudança fizer parte da solicitação.

## Chaves

Padrões observados:

| Forma | Contexto |
| --- | --- |
| UUID gerado pela aplicação | Entidades de negócio. |
| UUID v7 gerado pelo banco ou pela aplicação | Entidades cujo identificador segue ordem temporal. |
| Identificador numérico com sequência ou identidade | Tabelas de referência ou tabelas com sequência própria. |
| Chave composta | Tabelas associativas que usam a combinação das chaves relacionadas como identificador. |

Padrões recomendados:

- Defina uma chave primária para cada tabela, seguindo o tipo de identificador usado pelas tabelas semelhantes.
- Use como chave primária um identificador estável, que não mude durante a vida do registro.
- Represente chaves naturais exigidas pela regra, como documento ou código, por restrição de unicidade, mesmo quando a chave primária for um identificador gerado.
- Em tabelas associativas, garanta a unicidade da combinação das chaves relacionadas, por chave primária composta ou por restrição de unicidade.

Abordagem a evitar: usar como chave primária um atributo de negócio que pode ser corrigido ou alterado, quando outros registros dependem dele como referência.

## Relacionamentos

Padrões recomendados:

| Cardinalidade | Representação |
| --- | --- |
| Um para muitos | Coluna de chave estrangeira na tabela do lado muitos, referenciando a chave do lado um. |
| Um para um | Chave estrangeira em uma das tabelas, com restrição de unicidade nessa coluna. |
| Muitos para muitos | Tabela associativa com chaves estrangeiras para as duas tabelas relacionadas. Atributos do próprio relacionamento ficam na tabela associativa. |

Defina se cada relacionamento é obrigatório ou opcional e represente essa regra pela obrigatoriedade da coluna de chave estrangeira.

Defina o comportamento na exclusão do registro referenciado conforme a regra: impedir a exclusão enquanto houver dependentes, excluir os dependentes junto ou remover a referência. Quando o modelo usa inativação lógica, a exclusão física pode não ocorrer.

Padrões observados de relacionamento:

| Alternativa válida | Contexto |
| --- | --- |
| Coluna com o identificador do registro relacionado e chave estrangeira no banco | Relacionamentos dentro do mesmo contexto. |
| Identificador de registro de outro contexto, sem chave estrangeira | Bancos com schema por contexto, em que referências entre contextos são armazenadas como identificadores. |
| Relacionamento autorreferente | Hierarquias em que um registro referencia outro registro da mesma tabela. |

Ponto de revisão: coluna que armazena identificador de relacionamento dentro do mesmo contexto sem chave estrangeira, quando a integridade referencial é esperada.

Quando referências entre contextos não têm chave estrangeira, a consistência dessas referências depende da aplicação. Defina como a aplicação trata referências a registros inexistentes ou inativos.

## Normalização e desnormalização

Padrões recomendados:

- Modele os dados de forma que cada fato seja armazenado uma vez e que os atributos dependam da chave da tabela.
- Separe em tabelas próprias os grupos de atributos que se repetem ou que dependem de parte de uma chave composta.
- Use tabelas de referência para conjuntos de valores compartilhados que precisam de atributos próprios ou de manutenção independente.

Alternativa válida: desnormalização, com dados repetidos de forma controlada, quando houver necessidade comprovada de desempenho de leitura ou de preservação de valores históricos, como o valor de um item no momento de uma operação. Nesse caso, defina como os dados repetidos serão mantidos coerentes.

Abordagem a evitar: repetir dados em várias tabelas sem regra de atualização, o que permite divergência entre as cópias.

## Organização por schema e contexto

Padrões observados:

- um banco com schema para cada contexto, com referências entre contextos armazenadas como identificadores;
- várias fontes de dados na mesma aplicação, separadas por finalidade;
- banco acessado pela aplicação responsável pelos dados, enquanto outros processamentos consomem esses dados pela API.

Padrões recomendados:

- Coloque cada tabela no schema do contexto responsável por aqueles dados.
- Evite que um contexto altere diretamente tabelas de outro contexto quando a arquitetura define acesso por interfaces ou eventos.
- Siga a separação existente ao incluir novas tabelas.

## Status, inativação e ciclo de vida

Padrões observados:

- inativação lógica por coluna de status;
- status persistido como código curto, como `CHAR(1)`, com valores como ativo e inativo.

Padrões recomendados:

- Use inativação lógica quando os registros precisarem ser preservados para histórico, auditoria ou referências existentes, seguindo a convenção do modelo.
- Represente os status com os mesmos códigos e o mesmo tipo usados pelas tabelas semelhantes.
- Defina quais status são permitidos e quais transições são válidas.
- Defina se a unicidade de chaves naturais considera registros inativos.
- Quando consultas comuns considerarem somente registros ativos, defina esse filtro de forma consistente na aplicação.

Abordagem a evitar: excluir fisicamente registros referenciados por outros dados que precisam manter o histórico, quando a regra exigir preservação.

## Histórico, auditoria e concorrência

Padrões observados:

- colunas de data de criação e de atualização;
- coluna de versão para controle otimista de concorrência;
- auditoria de alterações registrada por eventos consumidos por um contexto de auditoria.

Padrões recomendados:

- Inclua colunas de auditoria, como datas de criação e atualização e identificação de quem realizou a alteração, quando as tabelas semelhantes as possuem e a regra exigir rastreabilidade.
- Inclua coluna de versão quando atualizações concorrentes do mesmo registro precisarem ser detectadas e as tabelas semelhantes adotarem controle otimista.
- Quando for necessário manter o histórico de alterações de valores, avalie uma tabela de histórico ou o registro por eventos, seguindo o mecanismo adotado pelo projeto.
- Preserve valores históricos que representam o estado no momento de uma operação, como valores usados em um cálculo concluído, quando alterações posteriores no cadastro de origem não devam modificar esse histórico.

Ponto de revisão: configuração de auditoria habilitada sem campos auditados.

## Dados pessoais e sensíveis

Obrigatório:

- Modele somente os dados pessoais necessários à finalidade da funcionalidade.
- Não armazene senhas em texto simples. Armazene senhas com o mecanismo de hash adotado pelo projeto.
- Não armazene credenciais e segredos de integração em colunas expostas por consultas de uso geral sem controle de acesso adequado.

Padrões recomendados:

- Identifique as tabelas e colunas que contêm dados pessoais para permitir a aplicação das regras de acesso, retenção e exclusão.
- Considere as regras de retenção ao definir inativação, exclusão e histórico.
- Evite duplicar dados pessoais em tabelas de histórico ou auditoria além do necessário.

## Titularidade dos dados

Padrão recomendado: quando os dados pertencem a uma empresa, organização ou outro titular, inclua no modelo a referência ao titular necessária para restringir o acesso no servidor, seguindo a forma usada pelas tabelas semelhantes.

## Evolução do modelo

Obrigatório:

- Registre alterações do modelo na ferramenta de migração do projeto.
- Preserve os dados existentes ou defina como serão migrados quando a estrutura mudar.
- Apresente alterações que removem dados, mudam o significado de colunas ou afetam integrações antes de aplicá-las.

Padrões recomendados:

- Prefira alterações compatíveis com a versão atual da aplicação quando a implantação ocorrer em etapas.
- Ao dividir ou unir tabelas, planeje a migração dos dados e a atualização das referências.
- Mantenha o modelo coerente com o mapeamento da aplicação.

## Diretrizes

### Obrigatórias

- Represente no modelo as regras de obrigatoriedade, unicidade, cardinalidade e ciclo de vida do domínio.
- Defina chave primária para cada tabela.
- Garanta por restrição no banco a unicidade exigida pelas regras.
- Siga as convenções de nomes, chaves, status e organização do modelo existente.
- Modele somente os dados pessoais necessários e proteja senhas e segredos.
- Registre alterações do modelo na ferramenta de migração e preserve os dados existentes.
- Apresente decisões de modelagem estruturalmente relevantes para validação antes de implementar.

### Recomendações

- Normalize o modelo e desnormalize somente com necessidade justificada.
- Use tabelas associativas para relacionamentos muitos para muitos.
- Mantenha integridade referencial dentro do mesmo contexto quando a regra a exigir.
- Documente decisões de modelagem que não sejam evidentes pela estrutura.

## Procedimento

1. Levante as regras do domínio e identifique as convenções do modelo existente.
2. Identifique entidades, atributos e obrigatoriedade.
3. Defina chaves primárias e restrições de unicidade.
4. Defina relacionamentos, cardinalidades e comportamento de exclusão.
5. Avalie normalização e necessidade de dados repetidos.
6. Defina status, inativação, auditoria, histórico e controle de concorrência conforme as convenções.
7. Identifique dados pessoais e referências ao titular.
8. Apresente decisões estruturais relevantes para validação.
9. Registre o modelo nas migrations e verifique a migração dos dados existentes.
10. Verifique a coerência com o mapeamento da aplicação e informe as validações realizadas e as pendências.

## Exemplos

Exemplo fictício de relacionamento muitos para muitos com tabela associativa e atributo do relacionamento:

```text
tb_cadastro
  id              chave primária
  nome            obrigatório
  documento       obrigatório, único
  status          obrigatório

tb_categoria
  id              chave primária
  nome            obrigatório, único

tb_cadastro_categoria
  cadastro_id     chave estrangeira para tb_cadastro
  categoria_id    chave estrangeira para tb_categoria
  dt_vinculo      obrigatório
  chave primária (cadastro_id, categoria_id)
```

Exemplo fictício de relacionamento um para muitos com inativação lógica:

```text
tb_cadastro
  id              chave primária
  status          obrigatório, 'A' ativo ou 'I' inativo
  versao          obrigatório, controle otimista
  dt_criacao      obrigatório

tb_contato
  id              chave primária
  cadastro_id     obrigatório, chave estrangeira para tb_cadastro
  email           obrigatório
  status          obrigatório
```

Exemplo fictício de diagrama dos relacionamentos:

```mermaid
erDiagram
    TB_CADASTRO ||--o{ TB_CONTATO : possui
    TB_CADASTRO ||--o{ TB_CADASTRO_CATEGORIA : classifica
    TB_CATEGORIA ||--o{ TB_CADASTRO_CATEGORIA : agrupa
```

Os nomes e códigos são ilustrativos. Use as convenções do modelo alterado.

## Validação

- As entidades e os atributos representam as regras do domínio.
- Cada tabela possui chave primária.
- A unicidade exigida pelas regras está garantida por restrição.
- As cardinalidades e a obrigatoriedade dos relacionamentos correspondem às regras.
- A integridade referencial está definida quando exigida dentro do mesmo contexto.
- Status, inativação, auditoria e controle de versão seguem as convenções do modelo.
- Dados pessoais estão limitados ao necessário, e senhas e segredos estão protegidos.
- As alterações estão registradas nas migrations e preservam os dados existentes.
- O modelo é coerente com o mapeamento da aplicação.
- Decisões estruturais relevantes foram apresentadas para validação.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Tipos de dados, restrições e SQL do PostgreSQL | [postgresql](../postgresql/SKILL.md) |
| Migrations com Liquibase | [liquibase](../liquibase/SKILL.md) |
| Desempenho de consultas e índices | [database-performance](../database-performance/SKILL.md) |
| Entidades e persistência em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Persistência em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |
| Organização de contextos e arquitetura | [software-architecture](../../architecture/software-architecture/SKILL.md) |
| Modelagem de dados na criação de novos projetos | [software-project-creation](../../boilerplate/software-project-creation/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [PostgreSQL: definição de dados](https://www.postgresql.org/docs/current/ddl.html)
- [PostgreSQL: restrições](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL](../postgresql/SKILL.md)
- [Liquibase](../liquibase/SKILL.md)
- [Persistência e migrations no Java e Spring Boot](../../backend/java-springboot/references/persistencia-e-migrations.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
