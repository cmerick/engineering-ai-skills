---
name: react-native-expo
description: Orienta análise, implementação, manutenção e testes de aplicações mobile com React Native, Expo e TypeScript. Utilize ao criar ou modificar telas, componentes, navegação, configuração do aplicativo, dependências nativas, permissões do dispositivo, armazenamento local, deep links, acesso à API ou builds de aplicações React Native com Expo.
---

# React Native e Expo

## Objetivo

Implementar e manter aplicações mobile com React Native, Expo e TypeScript de forma consistente com a organização, as versões e as convenções do projeto em que a alteração ocorre.

As orientações gerais de componentes, hooks, tipagem TypeScript e acesso à API estão na Skill [React e TypeScript](../react-typescript/SKILL.md). Esta Skill trata do que é específico de aplicações mobile: componentes nativos, navegação, configuração do Expo, dependências com código nativo, recursos do dispositivo, armazenamento e distribuição.

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou alteração de telas e componentes de uma aplicação React Native.
- Configuração de navegação entre telas.
- Alteração da configuração do aplicativo Expo, como `app.json`, `app.config.js` ou `app.config.ts`.
- Inclusão ou atualização de bibliotecas, inclusive as que exigem código nativo ou plugin de configuração.
- Uso de recursos do dispositivo, como câmera, localização, notificações ou arquivos, e das permissões correspondentes.
- Armazenamento de dados no dispositivo, incluindo tokens de sessão.
- Tratamento de deep links.
- Execução, build e verificação de compatibilidade do aplicativo.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique as versões do Expo SDK, do React Native, do React e do TypeScript no `package.json`.
2. Identifique se o projeto usa Expo e se os diretórios nativos `android/` e `ios/` são gerados pelo prebuild ou mantidos manualmente.
3. Identifique a biblioteca de navegação adotada, como Expo Router ou React Navigation.
4. Identifique se o desenvolvimento usa Expo Go ou um development build.
5. Localize uma tela semelhante já implementada e observe componentes, navegação, acesso à API, armazenamento e testes.
6. Verifique a configuração do aplicativo e os plugins declarados nela.
7. Identifique os scripts de execução, verificação de tipos, lint, testes e build.
8. Identifique as plataformas atendidas: Android, iOS e, quando aplicável, web.

Preserve as convenções do projeto alterado. Proponha uma mudança de convenção somente quando houver motivo técnico e confirme a decisão antes de aplicá-la.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no projeto alterado.
4. As diretrizes desta Skill e da Skill [React e TypeScript](../react-typescript/SKILL.md).
5. As recomendações gerais de engenharia de software.

Se o conflito envolver mudança arquitetural relevante, quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o projeto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Componentes e interface

Padrão recomendado:

- Use os componentes do React Native, como `View`, `Text`, `TextInput`, `Pressable` e `ScrollView`, e os componentes compartilhados já existentes no projeto.
- Renderize textos dentro de componentes `Text`.
- Use listas virtualizadas, como `FlatList`, para listas que podem crescer, com chave estável para cada item.
- Considere áreas seguras da tela, teclado virtual e tamanhos de tela diferentes nas telas alteradas.
- Verifique diferenças de comportamento entre Android e iOS quando o componente ou a API depender da plataforma. Use `Platform` somente quando o comportamento precisar diferir.
- Defina propriedades de acessibilidade, como rótulo e papel do elemento, nos controles interativos, seguindo a convenção do projeto.

Abordagem a evitar: usar elementos e APIs exclusivos do navegador, como `div` ou `window`, em código executado no aplicativo mobile, salvo quando o trecho for específico da plataforma web e estiver isolado para ela.

## Navegação

Alternativas válidas:

| Biblioteca | Característica |
| --- | --- |
| Expo Router | Navegação baseada em arquivos. Um arquivo adicionado ao diretório de rotas passa a ser uma rota. |
| React Navigation | Navegação configurada por navegadores e telas declarados no código. |

Obrigatório: siga a biblioteca de navegação e a organização de rotas já adotadas pelo projeto. Trocar a biblioteca de navegação é uma mudança estrutural e depende de decisão explícita.

Padrão recomendado:

- Tipar os parâmetros das rotas conforme a forma suportada pela biblioteca usada.
- Validar os parâmetros recebidos por uma rota antes de usá-los, principalmente quando puderem vir de links externos.
- Proteger telas que exigem autenticação ou permissão antes de exibir seu conteúdo. Essa proteção controla a navegação e não substitui a autorização no backend.

## Configuração do Expo

A configuração do aplicativo fica em `app.json`, `app.config.js` ou `app.config.ts`. Ela define, entre outros itens, nome, ícone, tela de abertura, esquema de deep link e plugins de configuração.

Padrão recomendado:

- Mantenha a forma de configuração já usada pelo projeto, estática ou dinâmica.
- Leia a configuração processada no código por meio do mecanismo indicado pela documentação do Expo, como `Constants.expoConfig`, em vez de importar o arquivo de configuração diretamente.
- Ao adicionar uma biblioteca que exige plugin de configuração, declare o plugin na configuração do aplicativo conforme a documentação da biblioteca.
- Em projetos cujos diretórios nativos são gerados pelo prebuild, faça alterações de configuração nativa pela configuração do aplicativo e pelos plugins, para que não sejam perdidas na próxima geração.

## Dependências e compatibilidade

Padrão recomendado:

- Instale bibliotecas com `npx expo install <pacote>`, que seleciona uma versão compatível com o projeto quando possível e avisa sobre incompatibilidades conhecidas.
- Antes de adicionar uma biblioteca de terceiros, verifique se ela é compatível com React Native e com a versão do Expo SDK do projeto.
- Verifique se a biblioteca exige código nativo, alteração de configuração nativa ou plugin de configuração. Nesse caso, o uso exige um development build, pois o Expo Go não inclui todo o código nativo necessário.
- Execute `npx expo-doctor` para verificar problemas de configuração e compatibilidade de dependências, quando o projeto usa esse fluxo.

Obrigatório: não adicione dependências nem atualize a versão do Expo SDK sem necessidade da tarefa e sem verificar o impacto sobre as demais dependências. Uma atualização do SDK depende de confirmação.

## Variáveis de ambiente e segredos

No Expo, variáveis com o prefixo `EXPO_PUBLIC_` podem ser lidas no código do aplicativo e são incorporadas ao pacote compilado. A leitura precisa usar a notação com ponto, como `process.env.EXPO_PUBLIC_API_URL`.

Obrigatório:

- Não coloque segredos, chaves privadas ou credenciais em variáveis `EXPO_PUBLIC_`, no código do aplicativo ou na configuração versionada. Esses valores ficam visíveis no aplicativo compilado.
- Quando uma integração exigir um segredo, faça a chamada por meio de um serviço no servidor, que mantém o segredo fora do aplicativo.
- Mantenha arquivos de ambiente locais, como `.env*.local`, fora do versionamento, conforme a configuração do projeto.

Padrão recomendado: use variáveis `EXPO_PUBLIC_` para valores que podem ser públicos, como a URL base da API de cada ambiente.

## Armazenamento no dispositivo

| Armazenamento | Uso adequado |
| --- | --- |
| AsyncStorage | Dados não sensíveis persistidos entre execuções, como preferências e estado de interface. Não é criptografado. |
| Armazenamento seguro, como `expo-secure-store` | Pequenos valores sensíveis, como tokens de sessão, armazenados com proteção do sistema operacional. |

Obrigatório:

- Não armazene tokens, senhas ou outros dados sensíveis em armazenamento não criptografado.
- Não envie tokens ou dados pessoais a serviços de monitoramento ou de registro de erros.

Padrão recomendado:

- Use o mecanismo de armazenamento já adotado pelo projeto para cada tipo de dado.
- Trate erros de leitura e gravação do armazenamento seguro. Valores muito grandes podem ser rejeitados pela plataforma.
- Ao encerrar a sessão, remova os dados de autenticação armazenados no dispositivo, conforme o fluxo de saída adotado pelo projeto.
- Evite persistir estado que contenha dados sensíveis de formulários junto com dados não sensíveis.

## Deep links e autenticação

Obrigatório:

- Não envie tokens ou informações sensíveis em deep links. O esquema de um deep link pode ser registrado por outro aplicativo.
- Trate os dados recebidos por deep link como entrada externa e valide-os antes do uso.
- Em fluxos OAuth 2.0 no aplicativo, use PKCE quando o provedor de identidade oferecer suporte, seguindo a biblioteca de autenticação adotada pelo projeto.

Padrão recomendado: use comunicação com a API por HTTPS.

## Permissões do dispositivo

Padrão recomendado:

- Solicite somente as permissões necessárias à funcionalidade e no momento em que ela for usada.
- Trate a recusa da permissão com uma mensagem e um comportamento alternativo, sem interromper o restante do aplicativo.
- Declare na configuração do aplicativo as descrições de uso exigidas pelas plataformas, quando a permissão as exigir.
- Use a biblioteca já adotada pelo projeto para acessar o recurso do dispositivo.

## Acesso à API e estado

Siga as orientações de serviços HTTP por recurso, modelos de resposta e tratamento de erros da Skill [React e TypeScript](../react-typescript/SKILL.md#acesso-à-api).

Padrão recomendado:

- Trate ausência de conexão e falhas de rede com mensagem ao usuário e possibilidade de nova tentativa, seguindo o comportamento adotado pelo aplicativo.
- Considere o comportamento do aplicativo ao voltar do segundo plano quando a tela depender de dados atualizados ou de sessão válida.

Os formulários com React Hook Form e Zod pertencem à Skill [React Hook Form e Zod](../react-hook-form-zod/SKILL.md). O estado remoto com TanStack Query pertence à Skill [TanStack Query](../tanstack-query/SKILL.md).

## Diretrizes

### Obrigatórias

- Siga a organização, a navegação, as bibliotecas e as versões do projeto alterado.
- Mantenha segredos fora do aplicativo, das variáveis `EXPO_PUBLIC_` e dos arquivos versionados.
- Armazene tokens e dados sensíveis somente em armazenamento seguro.
- Aplique a autorização das operações no backend. A proteção de telas no aplicativo não substitui essa verificação.
- Valide dados recebidos por deep links e parâmetros de rota de origem externa.
- Preserve a compatibilidade das dependências com a versão do Expo SDK e do React Native do projeto.
- Crie ou atualize testes para o comportamento alterado, seguindo o tipo de teste usado no projeto.
- Execute a verificação de tipos, o lint e os testes aplicáveis, e informe o que não foi executado e o motivo.

### Recomendações

- Verifique a tela alterada em Android e iOS quando a alteração depender de comportamento da plataforma.
- Exiba estados de carregamento, vazio e erro nas telas que dependem de dados remotos.
- Evite renderizações e requisições desnecessárias em listas e telas com atualização frequente.
- Remova imports sem uso e trechos comentados introduzidos pela alteração.

## Procedimento

1. Faça a inspeção inicial e escolha a tela semelhante que servirá de referência local.
2. Aplique a precedência das orientações quando houver divergência.
3. Confirme as plataformas, as permissões, o contrato da API e o comportamento esperado.
4. Implemente seguindo a organização, a navegação e as convenções do projeto.
5. Quando houver nova dependência, verifique a compatibilidade e a necessidade de configuração nativa ou plugin.
6. Trate armazenamento, permissões, deep links e falhas de rede envolvidos na alteração.
7. Crie ou atualize os testes do comportamento alterado.
8. Revise tipagem, dados sensíveis armazenados ou registrados, configuração do aplicativo e diferenças entre plataformas.
9. Execute a verificação de tipos, o lint, os testes e a verificação de compatibilidade aplicáveis.
10. Informe o que foi alterado, as validações executadas, as plataformas verificadas e as pendências.

## Exemplos

Exemplo fictício de leitura de configuração pública:

```ts
const apiUrl = process.env.EXPO_PUBLIC_API_URL;
```

Exemplo fictício de armazenamento de token de sessão com armazenamento seguro:

```ts
import * as SecureStore from 'expo-secure-store';

const CHAVE_TOKEN = 'token-sessao';

export async function salvarToken(token: string): Promise<void> {
  await SecureStore.setItemAsync(CHAVE_TOKEN, token);
}

export async function lerToken(): Promise<string | null> {
  return SecureStore.getItemAsync(CHAVE_TOKEN);
}

export async function removerToken(): Promise<void> {
  await SecureStore.deleteItemAsync(CHAVE_TOKEN);
}
```

Use esse mecanismo quando o projeto adotar `expo-secure-store`. Se o projeto usar outra biblioteca de armazenamento seguro, siga essa biblioteca.

## Validação

- A verificação de tipos conclui sem erros com o script definido no projeto.
- O lint conclui sem erros introduzidos pela alteração.
- Os testes do comportamento alterado passam.
- Em projetos Expo, `npx expo-doctor` não aponta incompatibilidades introduzidas pela alteração.
- A tela alterada funciona nas plataformas atendidas pelo projeto que puderam ser verificadas. Informe as plataformas que não foram verificadas.
- Nenhum segredo foi incluído no código, na configuração ou em variáveis `EXPO_PUBLIC_`.
- Tokens e dados sensíveis são armazenados em armazenamento seguro.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Componentes, hooks, tipagem e acesso à API em React com TypeScript | [react-typescript](../react-typescript/SKILL.md) |
| Formulários com React Hook Form e validação com Zod | [react-hook-form-zod](../react-hook-form-zod/SKILL.md) |
| Estado remoto, cache e atualização de consultas | [tanstack-query](../tanstack-query/SKILL.md) |
| Estilos com Tailwind CSS | [tailwind-css](../tailwind-css/SKILL.md) |
| Configuração de autenticação com provedor de identidade | [spring-security-keycloak](../../backend/spring-security-keycloak/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado. Enquanto uma Skill especializada estiver pendente, siga as convenções do projeto e a documentação oficial da biblioteca utilizada.

## Referências

- [Documentação oficial do React Native](https://reactnative.dev/docs/getting-started)
- [Segurança no React Native](https://reactnative.dev/docs/security)
- [Documentação oficial do Expo](https://docs.expo.dev/)
- [Variáveis de ambiente no Expo](https://docs.expo.dev/guides/environment-variables/)
- [Uso de bibliotecas no Expo](https://docs.expo.dev/workflow/using-libraries/)
- [Configuração do aplicativo Expo](https://docs.expo.dev/workflow/configuration/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
- [React e TypeScript](../react-typescript/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
