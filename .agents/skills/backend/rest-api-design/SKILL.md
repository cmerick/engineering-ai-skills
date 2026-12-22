---
name: rest-api-design
description: Orienta o desenho, a evolução, a documentação e a revisão de contratos de APIs REST, independentemente da linguagem e do framework do backend. Utilize ao definir ou alterar recursos, caminhos, métodos HTTP, códigos de status, corpos de requisição e resposta, formato de erros, filtros, paginação, ordenação, versionamento, compatibilidade com consumidores, operações de ativação e inativação, upload e download de arquivos ou documentação OpenAPI.
---

# Desenho de APIs REST

## Objetivo

Desenhar e evoluir contratos de APIs REST consistentes com as convenções da API em que a alteração ocorre e compatíveis com os consumidores existentes.

Esta Skill trata do contrato HTTP: recursos, caminhos, métodos, status, formatos de entrada e saída, erros, listagens e evolução. A implementação do contrato em cada plataforma pertence às Skills de backend indicadas em [Limites com outras Skills](#limites-com-outras-skills).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Definição de novos recursos e endpoints de uma API REST.
- Alteração de caminhos, métodos, parâmetros, status ou corpos de endpoints existentes.
- Definição do formato de respostas de sucesso e de erro.
- Definição de filtros, paginação e ordenação de listagens.
- Operações de mudança de estado, como ativação e inativação.
- Upload e download de arquivos pela API.
- Versionamento e evolução de contratos usados por consumidores existentes.
- Documentação do contrato, por exemplo com OpenAPI.
- Revisão de contratos quanto a consistência, compatibilidade e exposição de dados.
- Alinhamento entre o contrato da API e os clientes que a consomem.

## Pré-requisitos e contexto

Antes de desenhar ou alterar um contrato:

1. Identifique a API e o módulo responsáveis pelo recurso. Um repositório pode conter APIs com convenções diferentes.
2. Localize recursos equivalentes na mesma API e observe caminhos, métodos, status, nomes de campos, formato de erro e paginação.
3. Identifique o prefixo e o versionamento usados pela API, como `/api/v1`.
4. Identifique os consumidores do contrato, como aplicações web, aplicações mobile, integrações e processamentos, e verifique se algum depende de um formato anterior.
5. Verifique se existe documentação do contrato, como especificação OpenAPI, e se ela corresponde à implementação.
6. Confirme as regras de autorização da operação, seguindo a Skill de segurança aplicável.
7. Identifique as convenções de nomes dos campos, como camelCase, e o formato de datas e identificadores.

Preserve o contrato público existente. Uma alteração incompatível depende de solicitação explícita e de avaliação dos consumidores afetados.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e na API alterada.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver quebra de contrato, segurança, exposição de dados ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com a API em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção da API. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Recursos e caminhos

Padrões recomendados para recursos novos:

- Nomeie os caminhos por recursos, com substantivos no plural, como `/cadastros` e `/cadastros/{id}`.
- Represente recursos subordinados pelo caminho do recurso principal quando eles não tiverem uso independente, como `/cadastros/{id}/anexos`.
- Use o identificador no caminho para operações sobre um recurso específico.
- Receba filtros de listagem como parâmetros da consulta.
- Use a mesma forma de escrita dos recursos equivalentes. Caminhos compostos costumam usar hífen, como `/cadastros/recurso-recorrente`. Caminhos em camelCase são uma variação observada.
- Mantenha o prefixo e a versão usados pela API.

Abordagens a evitar em recursos novos:

- caminhos diferentes para a mesma operação;
- verbos no caminho para operações que correspondem aos métodos HTTP sobre o recurso, quando a API usa caminhos orientados a recursos;
- nomes de caminhos com grafias divergentes da convenção da API.

Contratos existentes podem usar caminhos definidos por compatibilidade com consumidores anteriores, como `interno/recurso/all` e `interno/recurso/byId?id=`. Preserve esses caminhos nos recursos que os utilizam.

## Métodos HTTP

A semântica dos métodos segue a especificação HTTP.

| Método | Semântica | Seguro | Idempotente |
| --- | --- | --- | --- |
| `GET` | Obter a representação do recurso | Sim | Sim |
| `POST` | Processar a representação enviada conforme a semântica do recurso, normalmente para criar um recurso | Não | Não |
| `PUT` | Criar ou substituir o estado do recurso pelo conteúdo enviado | Não | Sim |
| `PATCH` | Aplicar uma modificação parcial ao recurso | Não | Não necessariamente |
| `DELETE` | Remover a associação do recurso | Não | Sim |

Um método seguro não solicita alteração de estado no servidor. Um método idempotente produz o mesmo efeito pretendido no servidor quando repetido com a mesma requisição.

Obrigatório:

- Não use `GET` para operações que alteram estado.
- Preserve o método usado pelas operações equivalentes da API.

Padrões recomendados:

- Use `PUT` para substituição completa ou para operações que a API já representa com `PUT`, como ativação.
- Use `PATCH` para atualização parcial quando a API adotar esse método. Defina se campos ausentes são preservados e como um campo é removido.
- Ao atualizar com `PUT`, confirme se campos ausentes devem ser preservados ou substituídos, conforme a regra do recurso.
- Para operações que podem ser repetidas pelo cliente, como reenvio após falha de rede, considere o efeito da repetição. Quando uma criação repetida puder gerar duplicidade e o requisito exigir evitar esse efeito, avalie uma chave de idempotência fornecida pelo cliente, seguindo o mecanismo adotado pela API.

## Operações de mudança de estado

Convenção observada em cadastros:

| Operação | Método e caminho | Status |
| --- | --- | --- |
| Listar | `GET` na raiz do recurso | 200 |
| Consultar por identificador | `GET {id}` | 200 |
| Criar | `POST` na raiz | 201, com o recurso criado |
| Atualizar | `PUT {id}` | 204 |
| Ativar | `PUT {id}/ativar` | 202 |
| Inativar logicamente | `DELETE {id}/inativar` | 202 |

Essa convenção é um padrão observado. Use-a nos recursos da API que a seguem. Em APIs com outra convenção, siga a convenção dos recursos equivalentes.

Alternativas válidas:

| Forma | Quando utilizar |
| --- | --- |
| Sub-recurso de ação, como `PUT {id}/ativar` | A API já representa mudanças de estado dessa forma. |
| Atualização do campo de status por `PUT` ou `PATCH` no recurso | A API trata o status como campo do recurso e define as transições permitidas. |

Padrão recomendado: defina a resposta para a repetição de uma transição de estado. Uma operação de ativação pode rejeitar a repetição do status vigente como requisição inválida, quando essa for a regra do recurso.

## Códigos de status

Obrigatório: siga o status e o formato de resposta dos recursos equivalentes da mesma API.

Referência para recursos novos, quando a API não define outra convenção:

| Situação | Status |
| --- | --- |
| Consulta ou operação concluída com corpo de resposta | 200 |
| Recurso criado | 201 |
| Operação aceita para processamento ou mudança de estado conforme a convenção da API | 202 |
| Operação concluída sem corpo de resposta | 204 |
| Entrada inválida ou regra de negócio violada | 400 |
| Autenticação ausente ou inválida | 401 |
| Usuário autenticado sem permissão para a operação | 403 |
| Recurso inexistente | 404 |
| Conflito com o estado atual, como duplicidade | 409 |
| Conteúdo com sintaxe válida que não pode ser processado pelas regras | 422, quando a API adota esse status |
| Limite de requisições excedido | 429 |
| Falha inesperada no servidor | 500 |

Alternativas válidas por compatibilidade com consumidores anteriores:

- criação e atualização respondendo 200;
- falhas de negócio representadas por código no corpo, com HTTP 200;
- violação de restrição única respondendo 400, com mensagem associada à restrição.

Padrões recomendados:

- Na criação com status 201, inclua o cabeçalho `Location` com o endereço do recurso criado quando a API adotar esse cabeçalho.
- Use status de erro coerentes com a causa. Situações previstas, como recurso ausente ou conflito, não devem resultar em 500.
- Diferencie recurso inexistente de acesso negado conforme a política da API. Quando revelar a existência do recurso a quem não tem acesso for indesejado, a API pode responder 404 nesses casos.

## Corpos de requisição e resposta

Obrigatório:

- Defina a estrutura dos corpos de entrada e saída com campos declarados.
- Inclua na resposta somente os campos necessários ao consumidor do contrato.
- Mantenha credenciais, segredos e dados internos fora das respostas que não precisam deles.
- Não aceite na entrada campos controlados pelo servidor, como identificador gerado, status inicial, datas de auditoria e autoria da operação, quando esses valores devem ser definidos pelo servidor.

Padrões recomendados:

- Use nomes de campos consistentes entre os recursos da API.
- Use um formato consistente para datas e horários, como ISO 8601, e informe o fuso quando ele for relevante.
- Represente valores monetários e decimais com a precisão exigida pela regra, de forma consistente na API.
- Represente conjuntos de valores fixos com os mesmos códigos usados nos demais recursos.
- Defina o significado de valores nulos e de campos ausentes na entrada e na saída.

Abordagens a evitar:

- resposta em estrutura sem campos declarados, salvo exigência de compatibilidade;
- exposição de propriedades internas que outras respostas do mesmo recurso removem;
- resposta que devolve registros de persistência com relacionamentos internos, pois mudanças no carregamento alteram o contrato;
- contratos equivalentes declarados em mais de um lugar sem necessidade.

## Formato de erros

Padrão observado: corpo de erro comum com `message` e `timestamp`. Erros de validação podem acrescentar `errors` por campo, identificados por `fieldName`, usados pelo cliente para aplicar mensagens aos campos.

Alternativa válida para APIs novas: o formato Problem Details, definido pela RFC 9457, com o tipo de mídia `application/problem+json` e os membros `type`, `title`, `status`, `detail` e `instance`. O formato admite membros de extensão, como uma lista `errors` para erros de validação. Adote esse formato somente quando a API nova não precisar seguir um formato de erro existente.

Obrigatório:

- Preserve o formato de erro que os consumidores interpretam.
- Use o mesmo formato de erro em todos os endpoints da API, salvo contratos específicos mantidos por compatibilidade.
- Em falhas inesperadas, devolva mensagem genérica, sem detalhes internos, stack trace ou mensagens de sistemas externos.

Padrão recomendado: em erros de validação, identifique cada campo inválido de forma que o cliente possa associar a mensagem ao campo correspondente.

Contrato específico observado: consultas podem devolver falhas de negócio em um envelope com `uid`, `codigo` e `mensagem` e HTTP 200, para preservar compatibilidade com consumidores de um contrato anterior. Use essa forma somente nos endpoints que seguem esse contrato.

## Listagens, filtros, paginação e ordenação

Padrões recomendados:

- Receba filtros, página, tamanho e ordenação como parâmetros da consulta, com os nomes usados pelas demais listagens da API.
- Avalie paginação em listagens novas que possam crescer sem limite conhecido, quando o contrato esperado pelos consumidores permitir.
- Defina um tamanho de página padrão e um tamanho máximo.
- Inclua na resposta paginada as informações necessárias ao cliente para navegar, como total de elementos e de páginas, conforme o formato de paginação da API.
- Defina uma ordenação padrão estável, para que a paginação não repita nem omita elementos entre páginas.
- Restrinja os campos aceitos para ordenação aos campos previstos.
- Aplique filtros por titular no servidor, a partir do usuário autenticado, quando os dados pertencem a um titular.

Listagens que devolvem coleções completas são um padrão observado e permanecem válidas quando o contrato existente as exige.

Abordagem a evitar: aplicar filtros em memória depois de carregar todos os registros, quando o volume puder crescer.

## Versionamento e compatibilidade

Padrão observado: prefixo de versão da API aplicado por configuração, como `/api/v{version}`.

Obrigatório: preserve contratos HTTP públicos existentes, incluindo caminhos, métodos, parâmetros, status, nomes e tipos de campos e formato de resposta, salvo quando a alteração do contrato fizer parte da solicitação.

Mudanças que costumam quebrar consumidores:

- remover ou renomear campos da resposta;
- alterar o tipo ou o formato de um campo;
- tornar obrigatório um campo de entrada que era opcional;
- remover valores aceitos de um campo;
- alterar caminho, método ou status de uma operação;
- alterar o formato de erro;
- alterar o significado de um campo mantendo o nome.

Mudanças normalmente compatíveis:

- acrescentar campos opcionais à resposta, quando os consumidores ignoram campos desconhecidos;
- acrescentar campos opcionais à entrada;
- acrescentar novos endpoints.

Padrões recomendados:

- Prefira mudanças compatíveis.
- Quando uma mudança incompatível for necessária, apresente os consumidores afetados e a estratégia de transição antes de aplicá-la. As alternativas incluem nova versão da API e manutenção temporária do contrato anterior.
- Atualize a documentação do contrato junto com a alteração.

## Arquivos

Padrões recomendados:

- Defina o tipo de conteúdo, os formatos aceitos e o tamanho máximo dos arquivos enviados.
- Valide no servidor o tipo e o tamanho do arquivo.
- No download, defina o tipo de conteúdo e o nome do arquivo no cabeçalho `Content-Disposition`, conforme a convenção da API.
- Aplique às operações de upload, download e exclusão de arquivos a autorização exigida pelo recurso.
- Restrinja nomes de arquivos recebidos ao diretório previsto para o recurso.

## Documentação do contrato

Padrões recomendados:

- Mantenha a documentação do contrato, como a especificação OpenAPI, coerente com a implementação.
- Documente parâmetros, corpos, respostas de sucesso, respostas de erro e requisitos de autenticação de cada operação.
- Use exemplos com dados fictícios, sem dados pessoais reais nem credenciais.
- Verifique divergências entre documentação e implementação e registre-as quando a correção não fizer parte da tarefa.

## Segurança do contrato

Obrigatório:

- Toda operação que exige permissão deve ter a autorização aplicada no servidor.
- O contrato não deve permitir que o cliente defina o escopo de acesso a dados de um titular nem a autoria da operação.

Os detalhes de autenticação e autorização pertencem à Skill [Spring Security e Keycloak](../spring-security-keycloak/SKILL.md) quando a API usa essas tecnologias.

## Diretrizes

### Obrigatórias

- Siga as convenções de caminhos, métodos, status e formatos da API alterada.
- Preserve contratos públicos existentes, salvo quando a alteração fizer parte da solicitação.
- Use métodos HTTP conforme sua semântica e não use `GET` para alterar estado.
- Preserve o formato de erro interpretado pelos consumidores.
- Exponha nas respostas somente os campos necessários ao consumidor e mantenha segredos fora delas.
- Não aceite na entrada valores que devem ser definidos pelo servidor, como a autoria da operação.
- Apresente mudanças incompatíveis e os consumidores afetados antes de aplicá-las.
- Atualize os testes do contrato alterado e execute as validações aplicáveis, informando o que não foi executado e o motivo.

### Recomendações

- Mantenha nomes, formatos e estruturas consistentes entre os recursos.
- Use paginação em listagens novas que possam crescer, quando o contrato permitir.
- Atualize a documentação OpenAPI quando a API a mantiver.
- Alinhe o contrato com os clientes que o consomem, incluindo nomes de campos e formato de erros por campo.

## Procedimento

1. Faça a inspeção inicial e identifique as convenções da API e os recursos equivalentes.
2. Identifique os consumidores do contrato e os requisitos de compatibilidade.
3. Aplique a precedência das orientações quando houver divergência.
4. Defina caminhos, métodos, parâmetros e status conforme a convenção da API.
5. Defina os corpos de entrada e saída e o formato de erros.
6. Defina filtros, paginação e ordenação das listagens.
7. Verifique a autorização e os dados expostos.
8. Avalie a compatibilidade da alteração com os consumidores e apresente mudanças incompatíveis antes de aplicá-las.
9. Atualize a documentação e os testes do contrato.
10. Informe o contrato definido ou alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de contrato de um recurso que segue a convenção observada em cadastros:

```text
GET    /api/v1/cadastros?nome=exemplo&pagina=0&tamanho=20   200
GET    /api/v1/cadastros/{id}                               200
POST   /api/v1/cadastros                                    201
PUT    /api/v1/cadastros/{id}                               204
PUT    /api/v1/cadastros/{id}/ativar                        202
DELETE /api/v1/cadastros/{id}/inativar                      202
```

Os nomes dos parâmetros de paginação são ilustrativos. Use os nomes adotados pela API.

Exemplo fictício de resposta de criação:

```json
{
  "id": "6f1c2a9e-3b7d-4e8a-9c21-5d0f7b8e4a13",
  "nome": "Cadastro de exemplo",
  "ativo": true
}
```

Exemplo fictício de erro de validação no formato observado, com erros por campo:

```json
{
  "message": "Dados inválidos",
  "timestamp": "2026-01-15T10:30:00Z",
  "errors": [
    { "fieldName": "nome", "message": "campo é obrigatório" }
  ]
}
```

Exemplo fictício de erro no formato Problem Details, para uma API nova que adote esse formato:

```json
{
  "type": "https://api.example.com/problemas/validacao",
  "title": "Dados inválidos",
  "status": 400,
  "detail": "Um ou mais campos são inválidos.",
  "errors": [
    { "pointer": "#/nome", "detail": "campo é obrigatório" }
  ]
}
```

## Validação

- Caminhos, métodos e status seguem a convenção dos recursos equivalentes da API.
- Os métodos HTTP respeitam sua semântica.
- As respostas contêm somente os campos do contrato e não expõem segredos nem dados internos.
- Os erros seguem o formato interpretado pelos consumidores, incluindo erros por campo quando esse formato existir.
- As listagens aplicam filtros, paginação e ordenação conforme o contrato.
- Contratos existentes permanecem compatíveis, ou as mudanças incompatíveis foram apresentadas e aprovadas.
- A documentação do contrato corresponde à implementação, quando existir.
- Os testes do contrato alterado passam.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Implementação em backend Java com Spring Boot | [java-springboot](../java-springboot/SKILL.md) |
| Implementação em backend Node.js com TypeScript | [nodejs-typescript](../nodejs-typescript/SKILL.md) |
| Autenticação e autorização | [spring-security-keycloak](../spring-security-keycloak/SKILL.md) |
| Consumo da API em frontend web | [react-typescript](../../frontend/react-typescript/SKILL.md) |
| Estado remoto no cliente | [tanstack-query](../../frontend/tanstack-query/SKILL.md) |
| Erros por campo aplicados a formulários | [react-hook-form-zod](../../frontend/react-hook-form-zod/SKILL.md) |
| Documentação técnica | [technical-documentation](../../engineering/technical-documentation/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [RFC 9110: semântica HTTP](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9457: Problem Details para APIs HTTP](https://www.rfc-editor.org/rfc/rfc9457.html)
- [RFC 5789: método PATCH](https://www.rfc-editor.org/rfc/rfc5789.html)
- [Especificação OpenAPI](https://spec.openapis.org/oas/latest.html)
- [Java e Spring Boot](../java-springboot/SKILL.md)
- [DTOs, mapeamento e contratos da API](../java-springboot/references/dtos-mapeamento-e-api.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
