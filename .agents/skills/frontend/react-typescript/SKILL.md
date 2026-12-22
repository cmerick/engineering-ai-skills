---
name: react-typescript
description: Orienta análise, implementação, manutenção e testes de interfaces web com React e TypeScript. Utilize ao criar ou modificar componentes, páginas, rotas, hooks, serviços HTTP, modelos de resposta, estado de interface, proteção de rotas, tratamento de erros do cliente ou tipagem TypeScript em aplicações React.
---

# React e TypeScript

## Objetivo

Implementar e manter aplicações web com React e TypeScript de forma consistente com a organização, as bibliotecas e as convenções do projeto em que a alteração ocorre.

Esta Skill trata da estrutura da aplicação, dos componentes, da tipagem, do acesso à API, das rotas e do estado de interface. Os detalhes de formulários, estado remoto e estilos pertencem às Skills especializadas indicadas em [Limites com outras Skills](#limites-com-outras-skills).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou alteração de componentes, páginas e layouts em React com TypeScript.
- Definição ou ajuste de tipos, interfaces e modelos de resposta usados pela interface.
- Criação ou alteração de serviços HTTP por recurso.
- Organização de rotas, navegação e proteção de rotas por papéis.
- Estado de interface compartilhado entre componentes.
- Tratamento de erros de requisições exibidos ao usuário.
- Criação ou manutenção de testes do frontend.

Para aplicações mobile, use a Skill [React Native e Expo](../react-native-expo/SKILL.md).

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique as versões de React, TypeScript e da ferramenta de build no `package.json` e no arquivo de lock da aplicação alterada.
2. Verifique as opções do `tsconfig`, como `strict`, e os aliases de importação.
3. Identifique a organização adotada pela aplicação, conforme [Organização](#organização).
4. Localize uma funcionalidade semelhante já implementada e observe componentes, serviço HTTP, modelo de resposta, rota, estado e testes.
5. Verifique as bibliotecas já presentes para requisições, estado remoto, formulários, estado global, estilos, rotas e autenticação.
6. Identifique os scripts de build, verificação de tipos, lint e testes.
7. Confira o contrato da API consumida, incluindo formato de sucesso e de erro.

Preserve as convenções da aplicação alterada. Proponha uma mudança de convenção somente quando houver motivo técnico e confirme a decisão antes de aplicá-la.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e na aplicação alterada.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Quando uma regra documentada divergir do código, registre a divergência e considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra.

Se o conflito envolver mudança arquitetural relevante, quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com a aplicação em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Organização

Padrões observados:

- aplicações React com TypeScript;
- organização por funcionalidade, com páginas e componentes agrupados pela funcionalidade a que pertencem;
- código compartilhado separado das funcionalidades;
- pacotes compartilhados entre aplicações de frontend do mesmo repositório;
- serviços HTTP por recurso;
- modelos de resposta próprios da interface.

Exemplo fictício de organização por funcionalidade:

```text
src/
├── features/
│   └── cadastro/
│       ├── components/
│       ├── pages/
│       ├── services/
│       └── types/
├── shared/
│   ├── components/
│   └── http/
├── routes/
└── App.tsx
```

Obrigatório: siga a organização e os nomes de pastas já usados pela aplicação. Introduzir outra organização em uma aplicação existente é uma mudança estrutural e depende de decisão explícita.

Padrão recomendado: reutilize componentes e utilitários compartilhados quando a mesma necessidade já estiver atendida por eles. Quando aplicações do mesmo repositório compartilham pacotes, altere o pacote compartilhado somente depois de verificar os consumidores afetados.

## TypeScript

Padrões recomendados:

- Tipar props, retornos de funções exportadas, respostas da API e estado compartilhado.
- Preferir `unknown` a `any` para valores de origem desconhecida e restringir o tipo antes do uso.
- Representar estados mutuamente exclusivos com uniões discriminadas, por exemplo carregamento, sucesso e erro, quando isso evitar combinações inválidas.
- Usar tipos derivados de schemas de validação quando o projeto já define os contratos dessa forma.
- Manter os modelos de resposta alinhados ao contrato da API, sem incluir campos que a interface não utiliza.

Abordagem a evitar: desativar a verificação de tipos com `any`, `@ts-ignore` ou conversões forçadas para contornar um erro de tipagem sem corrigir a causa.

Obrigatório: não altere opções do `tsconfig` nem regras de lint para fazer a compilação passar, salvo quando essa alteração fizer parte da solicitação.

## Componentes e hooks

Padrões recomendados:

- Manter cada componente dedicado a uma responsabilidade de apresentação ou composição coerente.
- Extrair lógica reutilizável para hooks quando ela se repete ou mistura responsabilidades no componente, seguindo a forma já usada na aplicação.
- Usar chaves estáveis e únicas ao renderizar listas. Evite o índice do array como chave quando a lista puder ser reordenada, filtrada ou alterada.
- Atualizar estado de forma imutável, criando novos objetos e arrays.
- Declarar nas dependências dos hooks os valores usados pelo efeito, conforme a convenção do projeto e as regras do React.
- Tratar efeitos que iniciam requisições ou assinaturas para que resultados antigos não substituam resultados mais recentes e para que assinaturas sejam removidas ao desmontar o componente.

Abordagens a evitar:

- componentes excessivamente extensos que acumulam acesso à API, regras de apresentação e controle de formulário;
- efeitos usados para calcular valores que podem ser derivados durante a renderização;
- duplicação de estado que pode ficar inconsistente com a origem dos dados.

## Acesso à API

Padrão observado: serviços HTTP organizados por recurso, com modelos de resposta próprios.

Padrões recomendados:

- Concentrar as chamadas HTTP nos serviços do recurso, usando o cliente HTTP adotado pela aplicação.
- Tipar a resposta de cada operação conforme o contrato da API.
- Converter a resposta para o modelo usado pela interface quando os formatos diferirem, no local adotado pela aplicação.
- Obter a URL base da API pela configuração de ambiente do projeto.
- Preservar o tratamento de autenticação das requisições já configurado no cliente HTTP, como o envio do token.

O corpo de erro da API pode conter `message` e `timestamp`, e erros de validação podem acrescentar `errors` por campo, identificados por `fieldName`. Quando esse formato existir, use-o para exibir a mensagem geral e as mensagens dos campos.

Abordagem a evitar: condição de tratamento de erro no cliente que aceita qualquer status por combinação incorreta de comparações. Verifique se a condição distingue corretamente sucesso e falha.

O estado remoto obtido de uma API, incluindo cache e atualização após alterações, pertence à Skill de TanStack Query quando a aplicação usa essa biblioteca. Consulte o [catálogo de Skills](../../README.md) para verificar se o conteúdo dela está elaborado.

## Estado de interface

Padrão observado: estado de interface compartilhado com biblioteca de estado global.

Alternativas válidas:

| Forma | Quando utilizar |
| --- | --- |
| Estado local do componente | O estado é usado apenas pelo componente ou por filhos próximos. |
| Estado elevado ou contexto | O estado precisa ser compartilhado por uma parte da árvore de componentes. |
| Biblioteca de estado global | A aplicação já usa essa biblioteca para estado compartilhado entre funcionalidades. |

Padrão recomendado: mantenha no estado global somente o que precisa ser compartilhado. Dados obtidos da API permanecem sob o mecanismo de estado remoto adotado pela aplicação.

## Rotas e permissões

Padrões observados:

- autenticação no navegador com cliente do provedor de identidade;
- proteção de rotas por papéis.

Obrigatório:

- A restrição de rotas e a ocultação de ações no frontend controlam a navegação e a experiência do usuário. A autorização de cada operação deve ser aplicada no backend.
- Um componente de rota privada deve concluir a verificação de autenticação e de permissão antes de renderizar o conteúdo protegido.

Abordagem a evitar: componente de rota privada que renderiza o conteúdo antes de concluir a verificação de permissão executada depois da renderização.

Padrão recomendado: enquanto a verificação estiver em andamento, exiba o estado de carregamento adotado pela aplicação. Quando o acesso for negado, siga o redirecionamento ou a página de acesso negado já usados.

A configuração do provedor de identidade pertence à Skill de segurança correspondente, quando o conteúdo dela estiver elaborado.

## Formulários e validação

A validação de formulários com React Hook Form e schemas Zod pertence à Skill [React Hook Form e Zod](../react-hook-form-zod/SKILL.md).

Obrigatório:

- A validação no frontend não substitui a validação no servidor.
- Quando o frontend e o backend validam o mesmo campo, mantenha limites e obrigatoriedade equivalentes nas duas camadas.

## Estilos

Os estilos com Tailwind CSS pertencem à Skill correspondente. Em aplicações que usam outra solução de estilos, siga a solução e as convenções existentes. Consulte o [catálogo de Skills](../../README.md) para verificar a disponibilidade da Skill de Tailwind CSS.

## Diretrizes

### Obrigatórias

- Siga a organização, as bibliotecas e as convenções da aplicação alterada.
- Preserve o comportamento das rotas e dos fluxos existentes, salvo quando sua alteração fizer parte da solicitação.
- Mantenha a autorização das operações no backend. A proteção de rotas no frontend não substitui essa verificação.
- Conclua a verificação de permissão antes de renderizar conteúdo protegido.
- Mantenha tokens, credenciais e segredos fora do código versionado. Use a configuração de ambiente adotada pelo projeto para valores públicos de configuração do cliente.
- Não inclua em variáveis de ambiente expostas ao navegador valores que precisem permanecer secretos.
- Não renderize conteúdo recebido de usuários ou de APIs como HTML sem sanitização, quando a aplicação precisar exibir esse conteúdo como marcação.
- Crie ou atualize testes para o comportamento alterado, seguindo o tipo de teste usado na aplicação.
- Execute a verificação de tipos, o lint, os testes e o build aplicáveis, e informe o que não foi executado e o motivo.

### Recomendações

- Associe rótulos aos campos de formulário e permita o uso por teclado dos controles interativos.
- Exiba estados de carregamento, vazio e erro nas telas que dependem de dados remotos, seguindo os componentes existentes.
- Evite requisições repetidas para o mesmo dado durante uma renderização ou para cada item de uma lista.
- Remova imports sem uso e trechos comentados introduzidos pela alteração.
- Use nomes novos com a grafia correta e a convenção da aplicação.

## Procedimento

1. Faça a inspeção inicial e escolha a funcionalidade semelhante que servirá de referência local.
2. Aplique a precedência das orientações quando houver divergência.
3. Confirme o contrato da API, as permissões da rota e o comportamento esperado da interface.
4. Implemente seguindo a organização e as convenções da aplicação.
5. Trate os estados de carregamento, vazio e erro, e as mensagens de erro devolvidas pela API.
6. Verifique a proteção das rotas e ações afetadas.
7. Crie ou atualize os testes do comportamento alterado.
8. Revise tipagem, dependências de hooks, chaves de listas, dados expostos na interface e consistência com o contrato da API.
9. Execute a verificação de tipos, o lint, os testes e o build.
10. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de serviço HTTP por recurso, com modelo de resposta próprio:

```ts
export interface CadastroResponse {
  id: string;
  nome: string;
  ativo: boolean;
}

export async function buscarCadastro(id: string): Promise<CadastroResponse> {
  const resposta = await http.get<CadastroResponse>(`/cadastros/${id}`);
  return resposta.data;
}
```

O cliente `http` representa o cliente já configurado pela aplicação.

Exemplo fictício de união discriminada para o estado de uma consulta:

```ts
type EstadoConsulta<T> =
  | { situacao: 'carregando' }
  | { situacao: 'sucesso'; dados: T }
  | { situacao: 'erro'; mensagem: string };
```

## Validação

- A verificação de tipos conclui sem erros com o script definido no projeto.
- O lint conclui sem erros introduzidos pela alteração.
- Os testes do comportamento alterado passam. Testes de funções, schemas e cálculos podem usar Vitest quando essa for a ferramenta da aplicação.
- O build da aplicação conclui.
- O conteúdo protegido só é renderizado depois da verificação de permissão.
- As mensagens de erro da API são exibidas conforme o contrato de erros.
- Nenhum segredo foi incluído no código versionado ou em configuração exposta ao navegador.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Formulários com React Hook Form e validação com Zod | [react-hook-form-zod](../react-hook-form-zod/SKILL.md) |
| Estado remoto, cache e atualização de consultas | `tanstack-query` |
| Estilos com Tailwind CSS | `tailwind-css` |
| Aplicações mobile com React Native e Expo | [react-native-expo](../react-native-expo/SKILL.md) |
| Desenho de contratos de APIs REST | `rest-api-design` |
| Estratégia geral de testes | `testing` |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado. Enquanto uma Skill especializada estiver pendente, siga as convenções da aplicação e a documentação oficial da biblioteca utilizada, sem duplicar nesta Skill o conteúdo reservado a ela.

## Referências

- [Documentação oficial do React](https://react.dev/)
- [Documentação oficial do TypeScript](https://www.typescriptlang.org/docs/)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
