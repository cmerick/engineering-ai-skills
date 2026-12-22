---
name: tanstack-query
description: Orienta a implementação, a manutenção e os testes de estado remoto com TanStack Query em aplicações React e React Native com TypeScript. Utilize ao criar ou modificar consultas à API, chaves de consulta, cache, invalidação, mutações, paginação, consultas dependentes, atualização de dados após alterações, tratamento de carregamento e erro ou configuração do QueryClient.
---

# TanStack Query

## Objetivo

Implementar e manter o acesso a dados remotos com TanStack Query, incluindo consultas, cache, mutações e atualização dos dados exibidos, de forma consistente com as convenções e a versão usadas pelo projeto.

As chamadas HTTP e os modelos de resposta seguem a Skill [React e TypeScript](../react-typescript/SKILL.md). O envio de formulários segue a Skill [React Hook Form e Zod](../react-hook-form-zod/SKILL.md). Em aplicações mobile, aplicam-se também as orientações da Skill [React Native e Expo](../react-native-expo/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Leitura de dados de uma API com `useQuery` ou consultas equivalentes.
- Definição ou alteração de chaves de consulta.
- Criação, atualização ou exclusão de dados com `useMutation`.
- Atualização das consultas afetadas depois de uma alteração.
- Listagens paginadas ou com carregamento incremental.
- Consultas que dependem de um parâmetro ou do resultado de outra consulta.
- Configuração de cache, novas tentativas e atualização automática no `QueryClient`.
- Exibição de estados de carregamento, erro e ausência de dados.
- Testes de hooks e componentes que usam consultas.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique a versão de `@tanstack/react-query` no `package.json`. As APIs e as assinaturas dos callbacks diferem entre versões principais.
2. Verifique se o projeto usa TanStack Query ou outro mecanismo de estado remoto.
3. Localize a configuração do `QueryClient` e os valores padrão definidos pelo projeto, como `staleTime`, `retry` e atualização ao recuperar o foco.
4. Localize consultas e mutações semelhantes e observe a organização das chaves, os hooks reutilizáveis, a invalidação e o tratamento de erros.
5. Identifique os serviços HTTP usados pelas consultas e o contrato de erros da API.
6. Verifique se o projeto usa hooks próprios por recurso ou funções que centralizam a criação das chaves, e siga essa organização.
7. Identifique os scripts de verificação de tipos, lint e testes.

Preserve as convenções do projeto alterado. Se o projeto usa outro mecanismo de estado remoto, siga esse mecanismo. Introduzir TanStack Query depende de decisão explícita.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no projeto alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o projeto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Chaves de consulta

O TanStack Query identifica os dados em cache pela chave da consulta. A chave é um array no nível superior e precisa ser serializável.

Padrões recomendados:

- Inclua na chave todas as variáveis usadas pela função de consulta que podem mudar, como identificador, filtros, página e ordenação. Quando uma dessas variáveis muda, a consulta passa a usar a entrada de cache correspondente.
- Organize as chaves de forma hierárquica, começando pelo recurso, para permitir invalidar grupos de consultas pelo prefixo. Exemplo fictício: `['cadastros']`, `['cadastros', 'lista', filtros]` e `['cadastros', 'detalhe', id]`.
- Siga a convenção de chaves do projeto. Se o projeto centraliza as chaves por recurso, reutilize essa definição.
- Use valores serializáveis nas chaves.

A ordem das propriedades dentro de objetos da chave não altera a igualdade. A ordem dos itens do array altera.

Abordagem a evitar: usar a mesma chave para consultas que dependem de parâmetros diferentes, pois uma pode exibir os dados em cache da outra.

## Funções de consulta

A função de consulta devolve uma promise que resolve com os dados ou rejeita com erro.

Obrigatório:

- A função de consulta deve lançar erro ou rejeitar a promise quando a requisição falhar. Clientes como `fetch` não lançam erro para respostas HTTP malsucedidas, e a falha precisa ser convertida em erro para que a consulta entre no estado de erro.
- A função de consulta não deve resolver com `undefined` em caso de sucesso. Para representar ausência de resultado com sucesso, use `null`.

Padrões recomendados:

- Reutilize os serviços HTTP por recurso da aplicação dentro das funções de consulta.
- Tipar os dados devolvidos conforme o modelo de resposta.
- Repassar o `signal` recebido pela função de consulta ao cliente HTTP quando ele oferecer suporte a cancelamento, para interromper requisições que deixaram de ser necessárias.
- Use a opção `enabled` para consultas que só podem executar quando um parâmetro estiver disponível, como o identificador de um registro.
- Use `select` quando a interface precisar de uma parte ou de uma transformação dos dados, sem alterar o dado armazenado no cache.

## Cache e atualização automática

Por padrão, os dados em cache são considerados desatualizados imediatamente. Consultas desatualizadas são buscadas novamente em segundo plano quando uma nova instância é montada, quando a janela recupera o foco e quando a conexão é restabelecida. Consultas com falha são repetidas algumas vezes antes de o erro ser apresentado.

Padrões recomendados:

- Preserve os valores padrão configurados no `QueryClient` do projeto.
- Ajuste `staleTime` por consulta somente quando a frequência de atualização dos dados justificar, por exemplo para dados de referência que mudam raramente.
- Evite repetir automaticamente requisições que falharam por erro do cliente, como validação ou falta de permissão, quando o projeto permitir configurar essa regra.
- Não altere a configuração global do `QueryClient` para atender a uma única consulta. Configure a opção na consulta afetada.

## Mutações

Use `useMutation` para operações que alteram dados no servidor.

Padrões recomendados:

- Depois de uma mutação bem-sucedida, invalide as consultas afetadas com `invalidateQueries`, usando o prefixo das chaves do recurso. Consultas invalidadas que estão em uso são buscadas novamente.
- Quando a mutação permanecer em andamento até a atualização dos dados, retorne a promise da invalidação no callback correspondente.
- Use `setQueryData` para atualizar diretamente o cache quando a resposta da mutação contiver o dado atualizado e o projeto adotar essa forma.
- Use `isPending` da mutação para indicar o processamento e impedir ações repetidas, quando o projeto adotar esse comportamento.
- Trate falhas da mutação e exiba a mensagem conforme o contrato de erros da API.

Por padrão, mutações não são repetidas automaticamente após erro. Habilite novas tentativas somente para operações que podem ser repetidas com segurança, porque repetir uma criação pode gerar registros duplicados.

### Atualizações otimistas

Atualizações otimistas alteram a interface antes da confirmação do servidor.

Padrão recomendado: use atualização otimista somente quando a resposta imediata melhorar a experiência e o projeto já adotar esse comportamento ou a necessidade estiver clara. Quando o cache for alterado antes da resposta, preveja a reversão em caso de falha e invalide as consultas ao final para sincronizar com o servidor.

## Paginação

Padrões recomendados:

- Inclua página, tamanho e filtros na chave da consulta de listagens paginadas.
- Use o mecanismo de paginação adotado pelo projeto, como consultas por página ou `useInfiniteQuery` para carregamento incremental.
- Preserve os dados da página anterior durante a troca de página quando o projeto usar esse comportamento para evitar a substituição da lista pelo estado de carregamento.
- Respeite o contrato de paginação da API, incluindo nomes dos parâmetros e formato da resposta.

## Estados da interface

Padrão recomendado:

- Exiba os estados de carregamento inicial, atualização em segundo plano, erro e lista vazia, usando os componentes existentes.
- Diferencie o carregamento inicial, sem dados, da atualização em segundo plano, quando já existem dados exibidos.
- Ofereça nova tentativa em caso de erro quando isso fizer parte do comportamento da aplicação.

## Dados sensíveis e sessão

Obrigatório:

- Ao encerrar a sessão ou trocar o usuário autenticado, remova do cache os dados associados ao usuário anterior, usando o mecanismo adotado pelo projeto, como `queryClient.clear()` ou remoção das consultas correspondentes.
- Não inclua tokens ou credenciais nas chaves de consulta.

Padrão recomendado: quando os dados dependerem do usuário ou do titular autenticado, considere esse escopo na definição das chaves se mais de um escopo puder coexistir no cache.

## Diretrizes

### Obrigatórias

- Siga a versão, a configuração e as convenções de TanStack Query do projeto alterado.
- Inclua nas chaves as variáveis das quais a consulta depende.
- Faça a função de consulta sinalizar falhas como erro.
- Atualize ou invalide as consultas afetadas depois de mutações que alteram os dados exibidos.
- Remova do cache os dados do usuário ao encerrar a sessão.
- Crie ou atualize testes para o comportamento alterado, seguindo o tipo de teste usado no projeto.
- Execute a verificação de tipos, o lint e os testes aplicáveis, e informe o que não foi executado e o motivo.

### Recomendações

- Encapsule consultas e mutações de um recurso em hooks próprios quando o projeto seguir essa organização.
- Evite copiar dados de consultas para estado local ou global quando eles puderem ser lidos diretamente da consulta, para não manter duas fontes divergentes.
- Use as ferramentas de desenvolvimento do TanStack Query durante a análise de problemas de cache, quando estiverem disponíveis no projeto.

## Procedimento

1. Faça a inspeção inicial e identifique a versão, a configuração do `QueryClient` e a convenção de chaves.
2. Confirme o contrato da API, os parâmetros da consulta e as consultas afetadas por cada alteração.
3. Defina as chaves incluindo as variáveis da consulta.
4. Implemente a consulta ou a mutação reutilizando os serviços HTTP do projeto.
5. Defina a invalidação ou a atualização do cache depois das mutações.
6. Trate carregamento, erro e ausência de dados.
7. Verifique o comportamento do cache no encerramento da sessão quando a alteração envolver dados do usuário.
8. Crie ou atualize os testes do comportamento alterado.
9. Execute a verificação de tipos, o lint e os testes.
10. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de consulta com chave hierárquica e cancelamento:

```ts
import { useQuery } from '@tanstack/react-query';
import { buscarCadastro } from './cadastro-service';

export const cadastroKeys = {
  todos: ['cadastros'] as const,
  detalhe: (id: string) => ['cadastros', 'detalhe', id] as const,
};

export function useCadastro(id: string) {
  return useQuery({
    queryKey: cadastroKeys.detalhe(id),
    queryFn: ({ signal }) => buscarCadastro(id, signal),
    enabled: Boolean(id),
  });
}
```

O serviço `buscarCadastro` representa o serviço HTTP do recurso e precisa propagar falhas como erro.

Exemplo fictício de mutação com invalidação das consultas do recurso:

```ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { atualizarCadastro } from './cadastro-service';
import { cadastroKeys } from './cadastro-consultas';

export function useAtualizarCadastro() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: atualizarCadastro,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: cadastroKeys.todos }),
  });
}
```

A assinatura dos callbacks depende da versão instalada. Confirme a assinatura na documentação da versão usada pelo projeto.

## Validação

- A verificação de tipos conclui sem erros.
- O lint conclui sem erros introduzidos pela alteração.
- Os testes do comportamento alterado passam.
- As chaves incluem as variáveis usadas pelas consultas.
- Falhas de requisição aparecem como estado de erro da consulta.
- Depois de uma mutação, as consultas afetadas exibem os dados atualizados.
- O cache não mantém dados do usuário anterior depois do encerramento da sessão, quando a alteração envolve esse fluxo.

## Testes

Padrão recomendado:

- Nos testes de componentes e hooks que usam consultas, forneça um `QueryClient` próprio para cada teste, com novas tentativas desativadas, para isolar o cache e evitar espera por repetições.
- Simule os serviços HTTP e verifique os estados de sucesso, carregamento e erro, além da atualização após mutações.
- Siga a biblioteca de testes adotada pelo projeto.

A estratégia geral de testes pertence à Skill [Testes](../../engineering/testing/SKILL.md).

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Componentes, tipagem e serviços HTTP em React com TypeScript | [react-typescript](../react-typescript/SKILL.md) |
| Aplicações mobile com React Native e Expo | [react-native-expo](../react-native-expo/SKILL.md) |
| Formulários e envio com React Hook Form e Zod | [react-hook-form-zod](../react-hook-form-zod/SKILL.md) |
| Contrato das APIs REST consumidas | [rest-api-design](../../backend/rest-api-design/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Documentação do TanStack Query para React](https://tanstack.com/query/latest/docs/framework/react/overview)
- [Chaves de consulta](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)
- [Funções de consulta](https://tanstack.com/query/latest/docs/framework/react/guides/query-functions)
- [Invalidação de consultas](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [Mutações](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [Atualizações otimistas](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [Valores padrão](https://tanstack.com/query/latest/docs/framework/react/guides/important-defaults)
- [React e TypeScript](../react-typescript/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
