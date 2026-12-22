---
name: software-design
description: Orienta o design, a refatoração e a revisão de classes, funções, módulos e interfaces internas de software, independentemente da linguagem. Utilize ao definir responsabilidades, aplicar princípios de coesão, acoplamento e SOLID, escolher entre composição e herança, projetar interfaces e contratos internos, tratar duplicação, decidir sobre abstrações, aplicar padrões de projeto, nomear elementos, tratar erros ou avaliar a qualidade e a manutenção do código alterado.
---

# Design de software

## Objetivo

Projetar e manter classes, funções, módulos e interfaces internas com responsabilidades claras, acoplamento adequado e complexidade proporcional ao problema, respeitando as convenções do projeto.

Esta Skill trata do design no nível de código. A organização de um módulo em camadas com Clean Architecture ou arquitetura hexagonal pertence à Skill [Clean Architecture](../clean-architecture/SKILL.md). A arquitetura do sistema pertence à Skill [Arquitetura de software](../software-architecture/SKILL.md). O processo de revisão de alterações pertence à Skill [Revisão de código](../../engineering/code-review/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Definição de responsabilidades de novas classes, funções ou módulos.
- Decisão sobre onde implementar uma regra de negócio.
- Projeto de interfaces e contratos internos entre componentes.
- Escolha entre composição, herança e outras formas de reutilização.
- Avaliação de duplicação de código e de regras.
- Decisão sobre introduzir interfaces, abstrações ou padrões de projeto.
- Refatoração de código relacionada à tarefa em andamento.
- Definição de nomes de classes, funções, variáveis e módulos.
- Tratamento de erros e representação de estados.
- Avaliação da qualidade e da manutenção do código alterado.

## Pré-requisitos e contexto

Antes de implementar:

1. Entenda o requisito e o comportamento esperado da alteração.
2. Identifique a linguagem, o paradigma e as convenções do módulo alterado.
3. Identifique a organização do módulo e as dependências permitidas entre camadas e módulos.
4. Localize código semelhante e observe responsabilidades, nomes, interfaces e tratamento de erros.
5. Identifique componentes existentes que já implementam a regra ou o comportamento necessário.
6. Identifique os contratos públicos e internos que dependem do código alterado.
7. Identifique os testes existentes para o comportamento.

Preserve as convenções do projeto. Evite refatorações sem necessidade relacionada à tarefa ou a um risco relevante.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Se o conflito envolver mudança arquitetural relevante, quebra de contrato ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o contexto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Responsabilidade e coesão

Padrões recomendados:

- Mantenha cada classe, função ou módulo dedicado a uma responsabilidade coerente.
- Mantenha cada método dedicado a uma responsabilidade coerente com a camada em que está.
- Agrupe comportamentos e dados que mudam pelo mesmo motivo.
- Mantenha cada regra de negócio em um único ponto responsável, no componente adotado pelo módulo para essa finalidade.
- Extraia comportamento quando a extração reduzir a complexidade da alteração em curso ou quando o módulo já adotar essa separação.

Pontos de revisão:

- métodos extensos ou com múltiplas responsabilidades;
- services que acumulam orquestração, integração externa, montagem de mensagens e regras de negócio;
- componentes de interface que acumulam acesso à API, regras de apresentação e controle de formulário.

Abordagem a evitar: criar camadas ou abstrações apenas para dividir código que permanece simples.

## Acoplamento

Padrões recomendados:

- Respeite as dependências entre camadas e módulos definidas pelo projeto.
- Faça um componente depender somente do que precisa para cumprir sua responsabilidade.
- Prefira depender de interfaces quando o módulo já as define para o componente usado.
- Evite que detalhes de um componente, como estrutura interna ou mecanismo de acesso, sejam conhecidos por quem o utiliza sem necessidade.
- Evite estado global mutável compartilhado quando o estado puder ser passado explicitamente ou mantido pelo componente responsável.

Pontos de revisão:

- serviço de aplicação que depende de DTO HTTP, de classe de infraestrutura ou de implementação concreta quando existe interface;
- dependência de pacote de infraestrutura de outro módulo;
- componente que acessa diretamente dados internos de outro componente para executar regras que pertencem a ele.

## Princípios SOLID

Os princípios SOLID orientam o design de componentes. Aplique-os conforme o contexto e as convenções do projeto, sem introduzir estruturas que o módulo não adota.

| Princípio | Orientação |
| --- | --- |
| Responsabilidade única | Um componente deve ter um motivo principal para mudar, ligado a uma responsabilidade. |
| Aberto/fechado | Quando houver variações previstas de comportamento, permita acrescentar novas variações sem alterar o código que já funciona, por exemplo por meio de implementações de uma interface comum. |
| Substituição de Liskov | Uma implementação deve poder substituir o tipo que implementa sem quebrar as expectativas de quem o utiliza, incluindo pré-condições, pós-condições e comportamento em casos de erro. |
| Segregação de interfaces | Prefira interfaces específicas para cada necessidade dos consumidores, em vez de interfaces amplas que obrigam implementações a oferecer operações que não usam. |
| Inversão de dependência | Componentes de regra de negócio podem depender de abstrações, e os detalhes técnicos implementam essas abstrações, quando o módulo adota essa separação. |

Padrão observado: provedores de modelos ou de integração podem implementar uma interface comum e ser selecionados pelo mesmo fluxo. Essa forma permite acrescentar um provedor como nova implementação.

## Composição e herança

Padrões recomendados:

- Prefira composição para reutilizar comportamento, quando a relação entre os componentes não representar substituição de tipos.
- Use herança quando houver relação de substituição válida e o projeto adotar essa forma, como classes-base existentes.
- Ao estender uma classe-base existente, preserve o comportamento esperado pelos demais usuários dela.

Abordagem a evitar: herança usada somente para reutilizar código, quando a subclasse não puder substituir a classe-base em todos os usos.

## Interfaces e contratos internos

Padrões recomendados:

- Introduza interfaces quando o projeto já as utiliza para o tipo de componente ou quando houver necessidade concreta de substituição, isolamento ou teste.
- Defina interfaces em termos das necessidades de quem as utiliza.
- Exponha em interfaces compartilhadas somente os tipos necessários aos consumidores.
- Preserve contratos internos usados por outros componentes, salvo quando a alteração fizer parte da solicitação.
- Quando o projeto compartilha contratos entre módulos, reutilize o contrato compartilhado. Quando o projeto mantém cópias, atualize todas as cópias afetadas pela mudança.

Abordagens a evitar:

- abstrações prematuras ou excessivas;
- interfaces com uma única implementação criadas sem necessidade de substituição, isolamento ou teste e sem adoção pelo módulo;
- contratos equivalentes declarados em mais de um lugar sem necessidade.

## Duplicação

Padrões recomendados:

- Antes de copiar uma regra, verifique se ela pode ser reutilizada pelo componente que já a implementa, respeitando as dependências permitidas.
- Unifique duplicações quando os trechos representarem a mesma regra e mudarem pelo mesmo motivo.
- Quando a mesma regra precisar valer no backend e no frontend, mantenha os limites equivalentes.

Alternativa válida: manter trechos semelhantes separados quando representarem regras diferentes que podem evoluir de forma independente. Unificar esses trechos pode criar acoplamento entre comportamentos sem relação.

## Padrões de projeto

Padrões recomendados:

- Use um padrão de projeto quando ele resolver um problema presente no código e tornar a solução mais clara.
- Siga os padrões já usados pelo projeto para o mesmo tipo de problema.
- Nomeie os componentes de forma que a intenção seja compreensível, seguindo a convenção do projeto.

Abordagem a evitar: aplicar padrões de projeto sem problema que os justifique, aumentando a complexidade.

Exemplos de situações em que padrões podem ser adequados:

| Situação | Padrão possível |
| --- | --- |
| Várias implementações intercambiáveis de um comportamento, como provedores de integração | Estratégia, com interface comum |
| Criação de objetos com variações de configuração | Fábrica, quando o projeto adota essa forma |
| Adaptação de interface de sistema externo ao contrato interno | Adapter |
| Reação a acontecimentos por componentes desacoplados | Eventos e observadores, conforme o mecanismo do projeto |

## Estado e imutabilidade

Padrões recomendados:

- Prefira objetos imutáveis quando o projeto adota essa forma, como records de domínio.
- Atualize objetos imutáveis criando novas instâncias, por exemplo com métodos de enriquecimento como `withXxx`, quando o projeto usa esse padrão.
- Represente estados mutuamente exclusivos de forma que combinações inválidas não possam ser construídas, como uniões discriminadas quando a linguagem oferecer esse recurso.
- Limite a mutação de estado ao componente responsável por ele.

## Tratamento de erros

Padrões recomendados:

- Use os tipos de erro e o tratamento definidos pelo projeto.
- Sinalize situações previstas com os erros correspondentes, para que sejam tratadas conforme o contrato.
- Evite capturar erros e ignorá-los sem tratamento nem registro.
- Evite usar valores especiais, como nulos ou códigos ambíguos, para representar falhas quando o projeto usa erros explícitos.
- Preserve informações necessárias ao diagnóstico nos registros, sem expor dados sensíveis.

## Nomes

Padrões recomendados:

- Use nomes que expressem a intenção do elemento.
- Escreva nomes novos de pacotes, classes, arquivos e funções de acordo com a convenção do módulo e com a grafia correta.
- Siga o idioma e a combinação de idiomas usados nos nomes do módulo.
- Preserve nomes já publicados como pacote, classe usada por outros componentes ou contrato, enquanto a correção não fizer parte da solicitação.

Abordagem a evitar: reproduzir grafias incorretas em nomes novos.

## Código sem uso e comentários

Padrões recomendados:

- Em código novo ou alterado, mantenha somente os imports utilizados.
- Evite deixar trechos comentados dentro de fluxos ativos.
- Antes de reutilizar ou ampliar componentes existentes, confirme que participam de algum fluxo.
- Use comentários para explicar decisões que o código não expressa. Evite comentários que apenas repetem o código.

## Compatibilidade

Padrões recomendados:

- Use APIs e bibliotecas compatíveis com as versões declaradas no módulo.
- Não adicione dependências nem atualize versões sem necessidade da tarefa.
- Avalie o impacto de mudanças sobre contratos existentes.

## Diretrizes

### Obrigatórias

- Siga as convenções, a organização e as dependências permitidas do módulo alterado.
- Preserve contratos públicos e internos existentes, salvo quando a alteração fizer parte da solicitação.
- Mantenha regras de negócio no componente responsável adotado pelo módulo.
- Evite refatorações sem necessidade relacionada à tarefa ou a um risco relevante.
- Crie ou atualize testes do comportamento alterado e execute as validações aplicáveis, informando o que não foi executado e o motivo.

### Recomendações

- Mantenha responsabilidades coesas e acoplamento limitado ao necessário.
- Reutilize regras existentes antes de duplicá-las.
- Introduza abstrações e padrões somente quando houver necessidade concreta.
- Use nomes claros e coerentes com a convenção do módulo.
- Remova imports sem uso e trechos comentados introduzidos pela alteração.

## Procedimento

1. Entenda o requisito e identifique as convenções do módulo.
2. Localize código semelhante e componentes que já implementam o comportamento.
3. Aplique a precedência das orientações quando houver divergência.
4. Defina as responsabilidades dos componentes envolvidos.
5. Defina as dependências e os contratos internos necessários.
6. Implemente seguindo as convenções do módulo.
7. Revise coesão, acoplamento, duplicação, nomes, tratamento de erros e complexidade.
8. Verifique o impacto sobre contratos existentes.
9. Crie ou atualize os testes e execute as validações.
10. Informe o que foi alterado, as validações e as pendências.

## Exemplos

Exemplo fictício de variações de comportamento por interface comum, em TypeScript:

```ts
export interface Notificador {
  enviar(destinatario: string, mensagem: string): Promise<void>;
}

export class EnvioNotificacao {
  constructor(private readonly notificadores: ReadonlyMap<string, Notificador>) {}

  async enviar(canal: string, destinatario: string, mensagem: string): Promise<void> {
    const notificador = this.notificadores.get(canal);
    if (!notificador) {
      throw new Error(`Canal de notificação não suportado: ${canal}`);
    }
    await notificador.enviar(destinatario, mensagem);
  }
}
```

Um novo canal pode ser acrescentado como nova implementação de `Notificador`, registrada no mapa, sem alterar a lógica de seleção. Use essa forma quando o módulo adotar seleção por interface comum.

Exemplo fictício de enriquecimento imutável de um record de domínio, em Java:

```java
public record Cadastro(UUID id, String nome, List<Contato> contatos) {
    public Cadastro withContatos(List<Contato> novosContatos) {
        return new Cadastro(id, nome, List.copyOf(novosContatos));
    }
}
```

Exemplo fictício de união discriminada para estados mutuamente exclusivos, em TypeScript:

```ts
type ResultadoOperacao<T> =
  | { situacao: 'sucesso'; dados: T }
  | { situacao: 'falha'; motivo: string };
```

## Validação

- Cada componente alterado possui responsabilidade coerente.
- As dependências respeitam a organização e as dependências permitidas do módulo.
- Regras de negócio não foram duplicadas sem necessidade.
- Abstrações e interfaces introduzidas têm necessidade concreta ou seguem a convenção do módulo.
- Nomes novos seguem a convenção e a grafia correta.
- Erros são tratados conforme o padrão do projeto.
- Contratos existentes foram preservados.
- O código alterado não contém imports sem uso nem trechos comentados introduzidos pela alteração.
- Os testes do comportamento alterado passam.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Organização em camadas com Clean Architecture ou arquitetura hexagonal | [clean-architecture](../clean-architecture/SKILL.md) |
| Arquitetura do sistema, módulos e comunicação entre contextos | [software-architecture](../software-architecture/SKILL.md) |
| Processo de revisão de alterações | [code-review](../../engineering/code-review/SKILL.md) |
| Implementação em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Implementação em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |
| Componentes em React com TypeScript | [react-typescript](../../frontend/react-typescript/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Arquitetura e convenções no Java e Spring Boot: qualidade e manutenção](../../backend/java-springboot/references/arquitetura-e-convencoes.md#7-qualidade-e-manutenção)
- [Clean Architecture](../clean-architecture/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
