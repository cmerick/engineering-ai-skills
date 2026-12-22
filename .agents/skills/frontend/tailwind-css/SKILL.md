---
name: tailwind-css
description: Orienta a implementação, a manutenção e a revisão de estilos com Tailwind CSS em aplicações React, React Native e outras interfaces que usam essa biblioteca. Utilize ao criar ou modificar classes utilitárias, layout responsivo, tema, cores, espaçamentos, estados visuais, modo escuro, configuração do Tailwind, detecção de classes ou integração de estilos com componentes.
---

# Tailwind CSS

## Objetivo

Implementar e manter estilos com Tailwind CSS de forma consistente com a versão, o tema e as convenções do projeto em que a alteração ocorre.

As orientações de componentes e estrutura das aplicações estão nas Skills [React e TypeScript](../react-typescript/SKILL.md) e [React Native e Expo](../react-native-expo/SKILL.md). Esta Skill trata dos estilos aplicados com classes utilitárias e da configuração do Tailwind.

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou alteração de estilos de componentes, páginas e telas com classes do Tailwind.
- Ajuste de layout responsivo e de comportamento em diferentes tamanhos de tela.
- Definição ou alteração de cores, fontes, espaçamentos e outros valores do tema.
- Estilos de estados de interação, como foco, hover, desabilitado e inválido.
- Configuração do modo escuro, quando o projeto o utiliza.
- Alteração da configuração do Tailwind ou dos arquivos de estilo que o importam.
- Uso de classes do Tailwind em aplicações React Native por meio de biblioteca de integração, como NativeWind, quando o projeto adota essa integração.
- Revisão de estilos ausentes ou classes que não produzem efeito.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique a versão do `tailwindcss` no `package.json`. A configuração e algumas classes diferem entre as versões 3 e 4.
2. Localize a configuração do Tailwind: arquivo `tailwind.config.*` na versão 3, ou diretivas no CSS, como `@import "tailwindcss"` e `@theme`, na versão 4.
3. Identifique como o Tailwind é integrado ao build, por exemplo por PostCSS, plugin da ferramenta de build ou CLI.
4. Verifique os valores personalizados do tema, como cores, fontes e pontos de quebra.
5. Localize componentes semelhantes e observe a organização das classes, as variantes e o uso de componentes compartilhados.
6. Verifique se o projeto usa utilitários para combinar classes condicionalmente ou resolver conflitos entre classes.
7. Em React Native, verifique se existe integração do Tailwind e qual versão do Tailwind ela suporta.
8. Identifique os scripts de build, lint e testes.

Preserve a versão e a configuração do projeto. Atualizar a versão principal do Tailwind altera configuração e classes e depende de decisão explícita. Se o projeto usa outra solução de estilos, siga essa solução.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no projeto alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver alteração significativa da identidade visual, da configuração ou do comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o projeto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Versões e configuração

| Versão | Configuração observada na documentação oficial |
| --- | --- |
| Tailwind CSS 3 | Configuração em arquivo JavaScript, como `tailwind.config.js`, com a lista de arquivos analisados em `content`. Importação por diretivas `@tailwind`. |
| Tailwind CSS 4 | Importação com `@import "tailwindcss"`. Tema definido em CSS com `@theme`. Detecção automática dos arquivos de origem, com `@source` para incluir ou excluir caminhos. Arquivo de configuração JavaScript pode ser carregado com `@config`. |

Obrigatório: use a forma de configuração e as classes compatíveis com a versão instalada no projeto.

Padrão recomendado:

- Na versão 3, mantenha em `content` os caminhos dos arquivos que usam classes, incluindo pacotes compartilhados do repositório quando eles contiverem classes.
- Na versão 4, registre com `@source` arquivos que não são detectados automaticamente, como bibliotecas de componentes em `node_modules` que usam classes do Tailwind.
- Em repositórios com várias aplicações, confirme a partir de qual diretório o build analisa os arquivos.

## Nomes de classes

O Tailwind analisa os arquivos como texto para encontrar as classes usadas e gerar o CSS correspondente. Nomes montados por concatenação ou interpolação podem não ser encontrados.

Obrigatório: escreva os nomes das classes completos no código.

Abordagem a evitar:

```tsx
<button className={`bg-${cor}-600`}>Salvar</button>
```

Padrão recomendado: associe cada variação a classes completas:

```tsx
import type { ReactNode } from 'react';

const variantes = {
  primaria: 'bg-blue-600 hover:bg-blue-500 text-white',
  perigo: 'bg-red-600 hover:bg-red-500 text-white',
} as const;

type Variante = keyof typeof variantes;

export function Botao({ variante, children }: { variante: Variante; children: ReactNode }) {
  return <button className={`${variantes[variante]} rounded px-4 py-2`}>{children}</button>;
}
```

As cores do exemplo são ilustrativas. Use as cores do tema do projeto.

Quando uma classe precisar ser gerada sem aparecer nos arquivos analisados, use o mecanismo de inclusão explícita da versão instalada, como a lista `safelist` na versão 3 ou `@source inline()` na versão 4.

## Tema e consistência visual

Padrões recomendados:

- Use as cores, fontes, espaçamentos e pontos de quebra definidos no tema do projeto.
- Quando um valor visual se repetir e representar uma decisão de design, adicione-o ao tema no local usado pela versão instalada, em vez de repetir valores arbitrários.
- Use valores arbitrários, como `w-[327px]`, somente para casos pontuais que não pertencem à escala do tema.
- Reutilize componentes compartilhados para elementos repetidos, como botões, campos e cartões, para manter a aparência consistente.
- Mantenha a ordem e a organização das classes adotadas pelo projeto. Se o projeto usa plugin de ordenação de classes, preserve o resultado dele.

Abordagem a evitar: introduzir cores ou tamanhos fora do tema quando existe valor equivalente definido nele.

## Classes condicionais e conflitos

Padrões recomendados:

- Combine classes condicionais com o utilitário já adotado pelo projeto.
- Quando um componente aceita classes externas, siga a forma usada pelo projeto para resolver conflitos entre classes que definem a mesma propriedade. A ordem das classes no atributo não determina qual regra prevalece; prevalece a ordem das regras no CSS gerado.
- Use variantes de estado, como `hover:`, `focus-visible:`, `disabled:` e `aria-invalid:`, para estilos que dependem do estado do elemento.

Abordagem a evitar: usar o modificador de importância para resolver conflitos entre classes sem verificar a origem do conflito.

## Layout responsivo

Padrões recomendados:

- Siga a estratégia responsiva do projeto. As variantes de ponto de quebra do Tailwind aplicam estilos a partir da largura indicada, e os estilos sem variante valem para todas as larguras.
- Verifique o layout alterado em larguras de tela pequenas e grandes.
- Em aplicações mobile, considere as dimensões da tela e as áreas seguras conforme a Skill [React Native e Expo](../react-native-expo/SKILL.md).

## Acessibilidade

Padrões recomendados:

- Mantenha indicação visível de foco nos elementos interativos. Não remova o contorno de foco sem substituí-lo por outra indicação visível.
- Garanta contraste suficiente entre texto e fundo, inclusive em estados de hover, desabilitado e modo escuro.
- Não use somente a cor para comunicar estado, como erro de validação. Acompanhe a cor com texto ou outro indicador.
- Respeite a preferência por movimento reduzido em animações, quando o projeto tratar essa preferência.

## Modo escuro

Padrão recomendado: quando o projeto oferece modo escuro, aplique as variantes de modo escuro aos elementos alterados, seguindo a estratégia configurada no projeto. Quando o projeto não oferece modo escuro, não introduza esse comportamento sem solicitação.

## React Native

Em aplicações React Native, classes do Tailwind podem ser usadas por meio de uma biblioteca de integração, como NativeWind.

Padrões recomendados:

- Use a integração e a versão do Tailwind já configuradas no projeto. A integração pode exigir uma versão específica do Tailwind.
- Verifique se as classes usadas são suportadas pela integração em componentes nativos.
- Mantenha as versões das dependências nativas compatíveis com a versão do Expo SDK do projeto.

## Diretrizes

### Obrigatórias

- Siga a versão, a configuração, o tema e as convenções de estilos do projeto.
- Escreva nomes de classes completos, que possam ser detectados na análise dos arquivos.
- Preserve a indicação visível de foco dos elementos interativos.
- Não atualize a versão principal do Tailwind nem altere a configuração global sem necessidade da tarefa e sem confirmação.
- Execute o build aplicável para confirmar que os estilos foram gerados, e informe as verificações que não foram executadas e o motivo.

### Recomendações

- Extraia componentes compartilhados quando o mesmo conjunto de classes se repetir em vários lugares e o projeto adotar essa organização.
- Use `@apply` somente quando o projeto já o utiliza para estilos reutilizados. Prefira componentes para reutilizar conjuntos de classes.
- Remova classes sem efeito e estilos substituídos pela alteração.

## Procedimento

1. Identifique a versão do Tailwind, a configuração e o tema do projeto.
2. Localize componentes semelhantes e siga a organização de classes usada neles.
3. Implemente os estilos com classes completas e valores do tema.
4. Trate estados de interação, responsividade e modo escuro quando aplicáveis.
5. Verifique foco visível, contraste e indicação de estados além da cor.
6. Confirme que os arquivos alterados são analisados pela configuração do Tailwind.
7. Execute o build e revise visualmente o resultado nas larguras de tela relevantes.
8. Informe o que foi alterado, as verificações realizadas e as pendências.

## Exemplos

Exemplo fictício de extensão do tema na versão 4:

```css
@import "tailwindcss";

@theme {
  --color-marca: oklch(0.62 0.17 250);
}
```

Com essa definição, classes como `bg-marca` e `text-marca` ficam disponíveis. Na versão 3, a extensão equivalente fica no arquivo de configuração JavaScript.

Exemplo fictício de campo com estado inválido e foco visível:

```tsx
<input
  aria-invalid={invalido}
  className="rounded border border-gray-300 px-3 py-2 focus-visible:outline-2 focus-visible:outline-blue-600 aria-invalid:border-red-600"
/>
```

## Validação

- O build conclui e gera os estilos das classes usadas.
- As classes condicionais aparecem completas no código e produzem o estilo esperado.
- Os estilos usam os valores do tema do projeto.
- O layout alterado funciona nas larguras de tela relevantes.
- Os elementos interativos mantêm indicação visível de foco.
- Estados como erro não dependem somente da cor.
- Em React Native, as classes usadas são suportadas pela integração adotada.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Componentes e estrutura de aplicações React com TypeScript | [react-typescript](../react-typescript/SKILL.md) |
| Aplicações mobile com React Native e Expo | [react-native-expo](../react-native-expo/SKILL.md) |
| Formulários e mensagens de validação | [react-hook-form-zod](../react-hook-form-zod/SKILL.md) |
| Revisão de alterações | [code-review](../../engineering/code-review/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Documentação oficial do Tailwind CSS](https://tailwindcss.com/docs)
- [Detecção de classes nos arquivos](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Variáveis de tema](https://tailwindcss.com/docs/theme)
- [Guia de atualização para a versão 4](https://tailwindcss.com/docs/upgrade-guide)
- [Instalação do NativeWind](https://www.nativewind.dev/docs/getting-started/installation)
- [React e TypeScript](../react-typescript/SKILL.md)
- [React Native e Expo](../react-native-expo/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
