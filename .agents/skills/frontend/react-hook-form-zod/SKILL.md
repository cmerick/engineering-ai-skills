---
name: react-hook-form-zod
description: Orienta a implementação, a manutenção e os testes de formulários com React Hook Form e validação com schemas Zod em aplicações React, React Native e TypeScript. Utilize ao criar ou modificar formulários, campos, schemas de validação, mensagens de erro, valores iniciais, envio de dados, integração de erros devolvidos pela API ou tipos inferidos de schemas.
---

# React Hook Form e Zod

## Objetivo

Implementar e manter formulários com React Hook Form e validação por schemas Zod, de forma consistente com as convenções, as versões e os componentes do projeto em que a alteração ocorre.

Esta Skill trata do estado do formulário, da definição dos schemas, da exibição de erros, do envio e da relação entre a validação do formulário e a validação do servidor. As orientações gerais de componentes e tipagem estão na Skill [React e TypeScript](../react-typescript/SKILL.md). Em aplicações mobile, aplicam-se também as orientações da Skill [React Native e Expo](../react-native-expo/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou alteração de formulários de cadastro, edição, filtros ou autenticação.
- Definição ou alteração de schemas Zod usados para validar entradas.
- Exibição de mensagens de validação por campo.
- Preenchimento de formulários de edição com dados carregados da API.
- Aplicação aos campos dos erros de validação devolvidos pela API.
- Integração de componentes de entrada controlados ou de bibliotecas de interface ao formulário.
- Criação ou manutenção de testes de schemas e formulários.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique as versões de `react-hook-form`, `zod` e `@hookform/resolvers` no `package.json`. As APIs do Zod diferem entre versões principais, e o resolver precisa ser compatível com a versão instalada.
2. Verifique se o projeto usa React Hook Form e Zod ou outra biblioteca de formulário e validação.
3. Localize um formulário semelhante já implementado e observe schema, valores iniciais, componentes de campo, mensagens, envio e tratamento de erros da API.
4. Identifique os componentes de entrada compartilhados e a forma como eles se integram ao formulário.
5. Confira as regras de validação aplicadas pelo backend aos mesmos campos, incluindo obrigatoriedade, limites e formato.
6. Confira o formato dos erros de validação devolvidos pela API.
7. Identifique os scripts de verificação de tipos, lint e testes.

Preserve as convenções do projeto alterado. Se o projeto usa outra biblioteca de formulário ou validação, siga essa biblioteca. Introduzir React Hook Form ou Zod em um projeto que usa outra solução depende de decisão explícita.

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

## Schemas Zod

Padrão observado: contratos de entrada definidos por schema, com tipos inferidos.

Padrões recomendados:

- Defina o schema do formulário com Zod e derive os tipos TypeScript do schema, em vez de declarar o mesmo formato manualmente em outro lugar.
- Use `z.input` para o tipo dos valores do formulário e `z.output` para o tipo resultante da validação quando o schema transforma valores, por exemplo com conversão de texto em número. Quando não há transformação, `z.infer` representa os dois.
- Escreva mensagens de erro compreensíveis para o usuário, no idioma da aplicação, seguindo o padrão de mensagens do projeto.
- Use a sintaxe de validação e de mensagens compatível com a versão do Zod instalada.
- Valide relações entre campos, como confirmação de valor ou datas em ordem, com as verificações de objeto oferecidas pelo Zod, associando o erro ao campo correspondente.
- Mantenha schemas reutilizados em um único lugar quando o mesmo contrato for usado por mais de um formulário.

Abordagens a evitar:

- repetir no componente regras de validação que já estão no schema;
- converter valores com coerção automática sem verificar se a conversão aceita entradas que a regra deveria rejeitar, como texto vazio convertido em zero.

## Integração com React Hook Form

Padrões recomendados:

- Conecte o schema ao formulário com `zodResolver`, de `@hookform/resolvers/zod`, na opção `resolver` de `useForm`.
- Defina `defaultValues` para todos os campos, com valores compatíveis com o tipo de cada campo. Isso evita mudanças entre campo não controlado e controlado e mantém o envio previsível.
- Use `register` para campos nativos da web que expõem a referência do elemento.
- Use `Controller` para componentes controlados, componentes de bibliotecas de interface e campos do React Native.
- Siga o modo de validação usado pelos formulários do projeto. O padrão do React Hook Form valida no envio.
- Use `formState.isSubmitting` para impedir envios repetidos enquanto o envio estiver em andamento, quando o projeto adotar esse comportamento.

Quando um resolver está configurado, as regras de validação declaradas em `register` não são aplicadas. Concentre as regras no schema.

## Formulários de edição

Alternativas válidas para preencher o formulário com dados carregados:

| Forma | Quando utilizar |
| --- | --- |
| Renderizar o formulário depois que os dados chegarem e passá-los em `defaultValues` | Os dados são carregados pelo componente pai. |
| `defaultValues` assíncrono | O formulário carrega os próprios dados uma vez, na montagem. Trate falhas dentro da função e devolva valores de reserva. |
| Opção `values` | Os valores do formulário precisam acompanhar mudanças de dados externos. |
| `reset` | Os valores precisam ser substituídos depois da montagem, por exemplo após salvar. |

Padrão recomendado: siga a forma usada pelos formulários de edição existentes no projeto.

Em atualizações, confirme se campos não alterados devem ser enviados e como o contrato da API trata campos ausentes.

## Erros

### Erros de validação do formulário

Padrão recomendado:

- Exiba a mensagem de cada campo junto ao campo correspondente, usando `formState.errors`.
- Associe a mensagem ao campo para leitores de tela, por exemplo com `aria-describedby` e `aria-invalid` em formulários web, seguindo os componentes do projeto.
- Use os componentes de mensagem de erro já existentes.

### Erros devolvidos pela API

O corpo de erro da API pode conter `message` e `timestamp`. Erros de validação podem acrescentar `errors` por campo, identificados por `fieldName`.

Padrão recomendado:

- Quando a API devolver erros por campo, aplique cada mensagem ao campo correspondente com `setError`, usando o `fieldName` recebido.
- Quando o `fieldName` não corresponder a um campo do formulário, ou quando o erro não estiver associado a um campo, exiba a mensagem geral no local adotado pelo projeto.
- Preserve as mensagens devolvidas pela API quando elas forem destinadas ao usuário.

Abordagem a evitar: condição de tratamento de erro que aceita qualquer status por combinação incorreta de comparações, fazendo falhas serem tratadas como sucesso.

## Coerência com o servidor

Obrigatório:

- A validação do formulário não substitui a validação no servidor.
- Quando o frontend e o backend validam o mesmo campo, mantenha obrigatoriedade, limites e formato equivalentes nas duas camadas.

Padrão recomendado: quando uma regra do formulário divergir da regra do backend, registre a divergência e confirme qual regra deve prevalecer antes de alterar o comportamento.

Regras que dependem de dados persistidos, como duplicidade de documento, são verificadas pelo servidor. Exiba o erro devolvido pela API no campo correspondente quando o contrato permitir.

## Envio

Padrão recomendado:

- Envie o formulário com `handleSubmit`, que executa a validação antes de chamar a função de envio.
- Envie à API os dados validados, no formato esperado pelo contrato.
- Não envie campos que o servidor define, como autoria da operação, quando essa informação deve vir do usuário autenticado.
- Após o envio bem-sucedido, siga o comportamento do projeto, como navegação, mensagem de sucesso ou atualização dos dados exibidos.
- Não registre no console nem em serviços de monitoramento valores sensíveis digitados no formulário, como senhas.

O envio de alterações que atualizam dados exibidos por consultas pode exigir atualização do estado remoto. Esse comportamento pertence à Skill [TanStack Query](../tanstack-query/SKILL.md).

## Diretrizes

### Obrigatórias

- Siga a biblioteca de formulário, a biblioteca de validação e as versões do projeto alterado.
- Mantenha a validação no servidor e a equivalência das regras entre frontend e backend.
- Use APIs compatíveis com as versões instaladas de Zod e do resolver.
- Não registre valores sensíveis do formulário em logs ou serviços de monitoramento.
- Crie ou atualize testes para schemas e comportamentos alterados, seguindo o tipo de teste usado no projeto.
- Execute a verificação de tipos, o lint e os testes aplicáveis, e informe o que não foi executado e o motivo.

### Recomendações

- Reutilize os componentes de campo e de mensagem de erro do projeto.
- Mantenha os nomes dos campos do formulário alinhados aos nomes usados pelo contrato da API, quando isso simplificar o envio e a aplicação de erros por campo.
- Cubra nos testes de schema os casos válidos, os campos obrigatórios ausentes, os limites e os formatos inválidos.

## Procedimento

1. Faça a inspeção inicial e escolha o formulário semelhante que servirá de referência local.
2. Confirme as versões das bibliotecas e as regras de validação do backend para os mesmos campos.
3. Defina ou ajuste o schema e os tipos derivados dele.
4. Configure o formulário, os valores iniciais e a integração dos campos.
5. Exiba os erros de validação e aplique os erros por campo devolvidos pela API.
6. Implemente o envio conforme o contrato da API e o comportamento do projeto.
7. Crie ou atualize os testes dos schemas e do formulário.
8. Revise a equivalência das regras com o backend, a acessibilidade das mensagens e o tratamento de dados sensíveis.
9. Execute a verificação de tipos, o lint e os testes.
10. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de schema e formulário. A sintaxe das mensagens deve seguir a versão do Zod instalada no projeto.

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const cadastroSchema = z.object({
  nome: z.string().trim().min(2, 'Informe ao menos 2 caracteres'),
  email: z.string().email('Informe um e-mail válido'),
});

type CadastroForm = z.input<typeof cadastroSchema>;

export function CadastroFormulario({ onSalvar }: { onSalvar: (dados: CadastroForm) => Promise<void> }) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<CadastroForm>({
    resolver: zodResolver(cadastroSchema),
    defaultValues: { nome: '', email: '' },
  });

  return (
    <form onSubmit={handleSubmit(onSalvar)} noValidate>
      <label htmlFor="nome">Nome</label>
      <input id="nome" aria-invalid={Boolean(errors.nome)} aria-describedby="nome-erro" {...register('nome')} />
      {errors.nome && <span id="nome-erro">{errors.nome.message}</span>}

      <label htmlFor="email">E-mail</label>
      <input id="email" aria-invalid={Boolean(errors.email)} aria-describedby="email-erro" {...register('email')} />
      {errors.email && <span id="email-erro">{errors.email.message}</span>}

      <button type="submit" disabled={isSubmitting}>Salvar</button>
    </form>
  );
}
```

Em React Native, integre os campos com `Controller` e use os componentes de entrada do React Native.

Exemplo fictício de aplicação de erros por campo devolvidos pela API:

```ts
for (const erro of resposta.errors ?? []) {
  setError(erro.fieldName as keyof CadastroForm, { type: 'server', message: erro.message });
}
```

Use essa forma somente quando o contrato de erros da API fornecer `fieldName` e `message`, e confirme que o `fieldName` corresponde a um campo do formulário.

## Validação

- A verificação de tipos conclui sem erros.
- O lint conclui sem erros introduzidos pela alteração.
- Os testes dos schemas e do formulário alterado passam, incluindo casos válidos e inválidos.
- Campos obrigatórios, limites e formatos do formulário correspondem às regras do backend.
- Os erros por campo devolvidos pela API aparecem nos campos correspondentes quando o contrato fornece esses erros.
- O envio repetido durante o processamento é impedido quando o projeto adota esse comportamento.
- Nenhum valor sensível do formulário é registrado em logs.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Componentes, hooks e tipagem em React com TypeScript | [react-typescript](../react-typescript/SKILL.md) |
| Aplicações mobile com React Native e Expo | [react-native-expo](../react-native-expo/SKILL.md) |
| Atualização do estado remoto após o envio | [tanstack-query](../tanstack-query/SKILL.md) |
| Estilos dos campos e mensagens com Tailwind CSS | [tailwind-css](../tailwind-css/SKILL.md) |
| Validação e contrato de erros no backend Java | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Documentação do React Hook Form: useForm](https://react-hook-form.com/docs/useform)
- [Documentação do React Hook Form: primeiros passos](https://react-hook-form.com/get-started)
- [Resolvers do React Hook Form](https://github.com/react-hook-form/resolvers)
- [Documentação do Zod](https://zod.dev/)
- [React e TypeScript](../react-typescript/SKILL.md)
- [React Native e Expo](../react-native-expo/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
