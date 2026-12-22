---
name: code-review
description: Orienta a revisão de alterações de código, configuração, migrations, testes e documentação, com identificação de defeitos, riscos de segurança, quebras de contrato, problemas de consistência e desvios das convenções do projeto. Utilize ao revisar um pull request, um conjunto de mudanças locais, uma branch ou uma implementação antes da integração, ao classificar achados por severidade, ao verificar testes e validações ou ao apresentar o resultado de uma revisão técnica.
---

# Revisão de código

## Objetivo

Revisar alterações de software de forma sistemática, identificar problemas que afetam correção, segurança, contratos, consistência dos dados, desempenho e manutenção, e apresentar os achados com evidência, impacto e severidade.

Esta Skill trata do processo de revisão e da forma de relatar os achados. Os critérios técnicos específicos de cada tecnologia e disciplina ficam nas Skills especializadas indicadas em [Limites com outras Skills](#limites-com-outras-skills). A estratégia geral de testes pertence à Skill [Testes](../testing/SKILL.md). O fluxo de branches, commits e pull requests pertence à Skill [Fluxo de trabalho com Git](../git-workflow/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Revisão de um pull request ou de uma merge request.
- Revisão de alterações locais antes de commit ou integração.
- Revisão de uma branch em relação à branch de destino.
- Revisão de uma implementação produzida por um agente ou por outra pessoa.
- Verificação de aderência às convenções do projeto e às Skills aplicáveis.
- Avaliação dos testes e das validações que acompanham uma alteração.
- Revisão de migrations, contratos de API, configurações e documentação alterados.
- Revisão posterior a correções solicitadas em uma revisão anterior.

## Pré-requisitos e contexto

Antes de revisar:

1. Identifique o objetivo da alteração: requisito, correção, tarefa ou descrição do pull request.
2. Identifique o conjunto de mudanças a revisar e a base de comparação.
3. Identifique a aplicação e o módulo alterados e suas convenções.
4. Identifique as versões de linguagem, framework e dependências do módulo.
5. Identifique as regras internas do repositório aplicáveis à alteração.
6. Identifique as Skills especializadas aplicáveis às tecnologias alteradas.
7. Identifique os comandos de build, teste, lint e verificação de tipos do projeto.
8. Confirme se a solicitação pede somente a revisão ou também a correção dos problemas encontrados.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Quando uma regra documentada do projeto divergir do código implementado, registre a divergência e considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra documentada.

O relatório da revisão também segue a política de confidencialidade. Não inclua nele credenciais, tokens, dados sensíveis nem identificação de projetos usados como referência.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o contexto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Escopo da revisão

Obrigatório:

- Revise o conjunto de mudanças indicado pela solicitação.
- Quando a solicitação pedir somente a revisão, não altere os arquivos revisados.
- Avalie também o código existente que é chamado ou afetado pela alteração, quando necessário para verificar o comportamento.
- Diferencie problemas introduzidos pela alteração de problemas preexistentes. Informe problemas preexistentes separadamente quando forem relevantes ao risco da alteração.

Padrão recomendado: concentre a revisão no comportamento e nos riscos da alteração. Evite exigir refatorações sem relação com a alteração ou com um risco relevante.

## Procedimento de revisão

1. Entenda o objetivo da alteração e o comportamento esperado.
2. Obtenha a lista de arquivos alterados e as diferenças em relação à base.
3. Identifique as convenções do módulo e as Skills aplicáveis.
4. Leia cada alteração no contexto do arquivo e dos componentes relacionados.
5. Verifique correção, requisitos, segurança, contratos, dados, desempenho, design, testes e documentação, conforme as seções seguintes.
6. Execute as validações disponíveis, como build, testes, lint e verificação de tipos, quando a revisão incluir essa execução e o ambiente permitir.
7. Classifique os achados por severidade.
8. Apresente o resultado com os achados, as validações executadas e as limitações da revisão.

## Correção e requisitos

Verifique:

- se a alteração atende ao requisito solicitado;
- se há comportamento alterado fora do escopo da solicitação;
- se condições de limite, valores ausentes e entradas inválidas são tratados;
- se erros previstos seguem o tratamento e o contrato de erros do projeto;
- se exceções são capturadas e ignoradas sem tratamento nem registro;
- se estados e transições de status respeitam as regras do recurso;
- se alterações equivalentes foram aplicadas em todos os pontos que precisam do mesmo comportamento, incluindo cópias de contratos mantidas pelo projeto.

## Segurança

Verifique:

- autorização aplicada no servidor em cada operação que exige permissão, incluindo operações de anexos e alterações relacionadas;
- escopo de acesso por titular determinado no servidor, a partir do usuário autenticado ou de verificação de vínculo;
- autoria de operações obtida do usuário autenticado quando representa quem executou a ação;
- validação das entradas no servidor;
- endpoints públicos que devolvem dados cadastrais;
- rotas internas ou endpoints de monitoramento liberados sem a permissão exigida;
- credenciais, tokens, chaves ou segredos em arquivos versionados, respostas ou logs;
- exposição desnecessária de propriedades internas em respostas;
- nomes de arquivos recebidos usados na composição de caminhos sem restrição ao diretório previsto;
- destino de chamada externa definido por dado cadastrado sem restrição de destino;
- consultas construídas com concatenação de entradas.

Ao relatar um segredo encontrado, indique o arquivo e o tipo de informação, sem reproduzir o valor do segredo.

## Contratos

Verifique:

- mudanças em caminhos, parâmetros, status HTTP e formato de resposta de APIs existentes;
- mudanças em contratos de eventos consumidos por outros módulos;
- mudanças em nomes publicados, como pacotes e classes usados por outros componentes;
- compatibilidade com consumidores anteriores;
- formato de erros coerente com o contrato do projeto;
- respostas que devolvem registros de persistência com relacionamentos internos.

Mudanças que quebrem contratos existentes são achados relevantes quando a alteração do contrato não fizer parte da solicitação.

## Dados, transações e concorrência

Verifique:

- gravações relacionadas que precisam ser confirmadas juntas e estão fora de uma mesma transação;
- chamadas a sistemas externos dentro de transações e seu efeito sobre duração e consistência;
- compensações executadas dentro da transação que capturou a falha, sem garantia de que serão confirmadas;
- efeitos não reversíveis, como envio de mensagens e gravação de arquivos, sem tratamento de falha posterior;
- unicidade garantida somente por verificação prévia, sem restrição no banco;
- números sequenciais calculados por contagem de registros;
- jobs que podem executar em várias instâncias sem coordenação quando a execução duplicada causa efeito indevido;
- migrations que alteram estruturas já aplicadas ou que podem perder dados existentes;
- divergência entre entidade e definição da tabela quanto à obrigatoriedade;
- identificador de relacionamento sem chave estrangeira quando a integridade referencial é esperada dentro do mesmo contexto.

## Desempenho

Verifique:

- consultas executadas para cada item de uma lista;
- listagens novas sem paginação quando o volume pode crescer e o contrato permite paginação;
- filtros aplicados em memória depois da consulta quando poderiam ser aplicados na consulta;
- carregamento de dados além dos necessários à resposta.

## Design, arquitetura e convenções

Verifique:

- dependências entre camadas coerentes com a organização do módulo;
- dependências entre módulos coerentes com as dependências permitidas;
- responsabilidades acumuladas em métodos, classes ou componentes introduzidos pela alteração;
- duplicação de regras de negócio;
- abstrações prematuras ou excessivas;
- nomes novos coerentes com a convenção e a grafia do módulo;
- imports sem uso e trechos comentados introduzidos pela alteração;
- componentes reutilizados que não participam de nenhum fluxo;
- compatibilidade de APIs e bibliotecas com as versões do módulo;
- dependências adicionadas sem necessidade da alteração.

Uma diferença em relação a um padrão observado em outro contexto não é um defeito quando a alteração segue a convenção do módulo alterado.

## Testes

Verifique:

- se o comportamento novo ou alterado possui testes;
- se os testes cobrem o caminho de sucesso e as falhas previstas;
- se os testes verificam o comportamento, em vez de somente executar o código;
- se testes foram desativados, removidos ou enfraquecidos pela alteração;
- se caminhos de falha de operações com transação, compensação ou integração externa possuem testes;
- se o teste de verificação da estrutura dos módulos continua válido, quando existir;
- se os testes executados foram informados e se falhas foram relatadas.

A ausência de testes em uma aplicação existente não dispensa testes para comportamento novo ou alterado.

## Documentação e configuração

Verifique:

- documentação que diverge do comportamento implementado pela alteração;
- configurações que mudam comportamento entre ambientes sem necessidade;
- arquivos de exemplo de configuração sem segredos;
- arquivos gerados, temporários ou locais incluídos indevidamente.

## Severidade dos achados

| Severidade | Uso |
| --- | --- |
| Crítico | Falha de segurança, exposição de segredo ou dado sensível, perda ou corrupção de dados, ou defeito que impede o funcionamento da funcionalidade. |
| Alto | Comportamento incorreto em cenário relevante, quebra de contrato, ausência de autorização exigida ou inconsistência de dados. |
| Médio | Problema de manutenção, desempenho, cobertura de testes ou desvio de convenção com impacto concreto na alteração. |
| Baixo | Ajuste de clareza, nome, comentário ou organização sem impacto relevante no comportamento. |

Padrão recomendado: atribua a severidade pelo impacto demonstrável. Quando o impacto depender de uma condição não confirmada, informe essa condição.

## Formato do relatório

Apresente primeiro os achados, ordenados da maior para a menor severidade.

Para cada achado, informe:

- severidade;
- arquivo e linha ou trecho correspondente;
- descrição do problema;
- impacto ou cenário em que o problema ocorre;
- sugestão de correção, quando houver uma correção adequada às convenções do projeto.

Depois dos achados, informe:

- validações executadas e seus resultados;
- validações não executadas e o motivo;
- dúvidas ou decisões que dependem do autor da alteração;
- problemas preexistentes relevantes, separados dos introduzidos pela alteração.

Quando não houver achados, informe isso explicitamente e registre as limitações da revisão, como testes não executados ou comportamentos que não puderam ser verificados.

Padrões recomendados:

- Baseie cada achado em evidência do código ou do comportamento.
- Descreva o problema de forma objetiva e específica.
- Evite apresentar preferências de estilo como defeitos quando o código segue a convenção do projeto.
- Evite repetir o mesmo problema em vários achados quando uma descrição agrupada for suficiente.

## Diretrizes

### Obrigatórias

- Revise o conjunto de mudanças indicado e respeite o escopo da solicitação.
- Não altere os arquivos revisados quando a solicitação pedir somente a revisão.
- Avalie a alteração pelas convenções do módulo alterado e pela precedência das orientações.
- Verifique segurança, autorização e exposição de dados e segredos.
- Verifique impacto sobre contratos existentes.
- Informe achados com localização, descrição, impacto e severidade.
- Informe as validações executadas, as não executadas e as limitações da revisão.
- Não reproduza valores de segredos encontrados no relatório.

### Recomendações

- Priorize defeitos de comportamento, segurança e consistência sobre questões de estilo.
- Diferencie problemas introduzidos pela alteração de problemas preexistentes.
- Relacione os achados técnicos às Skills especializadas quando elas detalharem o critério.
- Sugira correções compatíveis com as convenções do projeto.

## Exemplos

Exemplo fictício de achado:

> **Alto** — `src/cadastro/CadastroService.ts`, linha 48
>
> A atualização grava o cadastro e seus contatos em duas operações separadas, sem transação. Se a gravação dos contatos falhar, o cadastro permanece alterado e os contatos ficam no estado anterior.
>
> Sugestão: reunir as duas gravações na mesma transação, seguindo a forma usada pelas demais operações de escrita do módulo.

Exemplo fictício de resultado sem achados:

> Nenhum problema foi identificado nas alterações revisadas.
>
> Validações: os testes do módulo foram executados e passaram. A verificação de tipos concluiu sem erros.
>
> Limitação: o comportamento da integração externa não foi executado, porque depende de um ambiente indisponível nesta revisão.

## Validação

- Todos os arquivos alterados no escopo foram revisados.
- O objetivo da alteração foi comparado com o comportamento implementado.
- Segurança, contratos, dados, transações, desempenho, design e testes foram considerados conforme aplicável.
- Cada achado possui localização, descrição, impacto e severidade.
- Os achados estão ordenados por severidade.
- Problemas preexistentes relevantes estão separados dos introduzidos.
- As validações executadas e não executadas foram informadas.
- O relatório não reproduz segredos nem dados sensíveis.
- Os arquivos revisados permaneceram inalterados quando a solicitação pedia somente a revisão.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Backend com Java e Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Backend com Node.js e TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |
| Autenticação e autorização com Spring Security e Keycloak | [spring-security-keycloak](../../backend/spring-security-keycloak/SKILL.md) |
| Contratos de APIs REST | [rest-api-design](../../backend/rest-api-design/SKILL.md) |
| Interfaces web com React e TypeScript | [react-typescript](../../frontend/react-typescript/SKILL.md) |
| Aplicações mobile com React Native e Expo | [react-native-expo](../../frontend/react-native-expo/SKILL.md) |
| Estilos com Tailwind CSS | [tailwind-css](../../frontend/tailwind-css/SKILL.md) |
| PostgreSQL | [postgresql](../../database/postgresql/SKILL.md) |
| Migrations com Liquibase | [liquibase](../../database/liquibase/SKILL.md) |
| Modelagem de dados | [database-modeling](../../database/database-modeling/SKILL.md) |
| Desempenho de consultas | [database-performance](../../database/database-performance/SKILL.md) |
| Organização com Clean Architecture ou arquitetura hexagonal | [clean-architecture](../../architecture/clean-architecture/SKILL.md) |
| Design de classes e responsabilidades | [software-design](../../architecture/software-design/SKILL.md) |
| Arquitetura do sistema e módulos | [software-architecture](../../architecture/software-architecture/SKILL.md) |
| Estratégia geral de testes | [testing](../testing/SKILL.md) |
| Documentação técnica | [technical-documentation](../technical-documentation/SKILL.md) |
| Branches, commits e pull requests | [git-workflow](../git-workflow/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Política de confidencialidade: qualidade e manutenção de código](../../comum/confidencialidade.md#7-qualidade-e-manutenção-de-código)
- [Política de confidencialidade: transações e consistência](../../comum/confidencialidade.md#8-transações-e-consistência)
- [Arquitetura e convenções no Java e Spring Boot: qualidade e manutenção](../../backend/java-springboot/references/arquitetura-e-convencoes.md#7-qualidade-e-manutenção)
- [Testes do backend Java](../../backend/java-springboot/references/testes.md)
- [Catálogo de Skills](../../README.md)
- [Padrões da biblioteca](../../comum/standards.md)
