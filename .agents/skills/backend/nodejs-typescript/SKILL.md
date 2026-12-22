---
name: nodejs-typescript
description: Orienta análise, implementação, manutenção e testes de aplicações backend com Node.js e TypeScript. Utilize ao criar ou modificar APIs, rotas, middlewares, controllers, services, repositories, validação de entradas, tratamento de erros, acesso a dados com ORM, configuração por variáveis de ambiente, autorização de operações, transações, integrações externas ou testes em backends Node.js, incluindo aplicações Express e outros frameworks usados pelo projeto.
---

# Node.js e TypeScript

## Objetivo

Implementar e manter aplicações backend com Node.js e TypeScript de forma consistente com o framework, a organização e as convenções do projeto em que a alteração ocorre.

Esta Skill trata da estrutura do backend, do fluxo das requisições, da validação, do acesso a dados, do tratamento de erros, da segurança da implementação e dos testes. O desenho de contratos de APIs REST e os detalhes de banco de dados pertencem às Skills especializadas indicadas em [Limites com outras Skills](#limites-com-outras-skills).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação ou evolução de endpoints HTTP em backend Node.js com TypeScript.
- Criação ou alteração de rotas, middlewares, controllers, services e repositories.
- Validação de entradas com schemas ou com o mecanismo adotado pelo projeto.
- Tratamento de erros e definição do corpo de resposta de erro.
- Acesso a dados com ORM ou com o cliente de banco usado pelo projeto.
- Alterações de esquema registradas pelas migrations do ORM ou da ferramenta de migração do projeto.
- Configuração da aplicação por variáveis de ambiente.
- Autorização de operações e proteção de dados associados a um titular.
- Chamadas a sistemas externos, operações com arquivos e processamento assíncrono.
- Criação ou manutenção de testes do backend.

Para backend em Java com Spring Boot, use a Skill [Java e Spring Boot](../java-springboot/SKILL.md).

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique a versão do Node.js exigida pelo projeto, por exemplo no campo `engines` do `package.json`, em arquivo de versão do Node.js ou na imagem usada para execução.
2. Identifique as versões do TypeScript, do framework HTTP, como Express, Fastify ou NestJS, do ORM, da biblioteca de validação e da ferramenta de testes.
3. Verifique o gerenciador de pacotes pelo arquivo de lock presente e use o mesmo gerenciador ao alterar dependências.
4. Verifique o sistema de módulos: o campo `type` do `package.json`, as extensões dos arquivos e as opções `module` e `moduleResolution` do `tsconfig`.
5. Verifique as opções do `tsconfig`, como `strict`, e os aliases de importação.
6. Identifique a organização adotada pela aplicação, conforme [Organização](#organização).
7. Localize um recurso semelhante já implementado e observe rota, validação, controller, service, repository, resposta, autorização, tratamento de erros e testes.
8. Identifique como a aplicação carrega a configuração e quais variáveis de ambiente ela exige.
9. Identifique os scripts de build, verificação de tipos, lint, migrations e testes.

Preserve o framework, as versões e as convenções do projeto alterado. Trocar o framework HTTP, o ORM ou a biblioteca de validação é uma mudança relevante e depende de decisão explícita.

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

Não introduza bibliotecas, frameworks ou ferramentas sem verificar se são compatíveis com o contexto, as versões e as dependências do projeto.

## Organização

Padrão observado: uma API Express em TypeScript organiza cada recurso em um módulo que reúne rotas, validação, controller, service e repository. Os módulos podem ser objetos exportados, com dependências importadas diretamente.

Fluxo recorrente:

```text
Rota → validação → controller → service → repository → ORM → banco de dados
```

Exemplo fictício de módulo por recurso:

```text
src/
├── modules/
│   └── cadastro/
│       ├── cadastro.routes.ts
│       ├── cadastro.schema.ts
│       ├── cadastro.controller.ts
│       ├── cadastro.service.ts
│       └── cadastro.repository.ts
├── middlewares/
├── config/
└── app.ts
```

Alternativas válidas:

| Organização | Quando utilizar |
| --- | --- |
| Módulos por recurso, com rotas, validação, controller, service e repository | A aplicação já agrupa os arquivos de cada funcionalidade dessa forma. |
| Pastas por responsabilidade técnica, como `routes`, `controllers`, `services` e `repositories` | A aplicação já separa o código por tipo de componente. |
| Módulos, controllers e providers do framework | A aplicação usa um framework com estrutura própria, como NestJS. |
| Organização hexagonal, com ports e adapters | A aplicação já separa domínio, aplicação e infraestrutura por interfaces. |

Obrigatório: siga a organização e os nomes de arquivos já usados pela aplicação. Introduzir outra organização em uma aplicação existente é uma mudança arquitetural e depende de decisão explícita.

Responsabilidades recomendadas quando a aplicação segue o fluxo de módulos por recurso:

| Componente | Responsabilidade |
| --- | --- |
| Rota | Associar método e caminho ao middleware de validação, à autorização e ao controller. |
| Validação | Verificar corpo, parâmetros e consulta com o schema da entrada. |
| Controller | Ler os dados validados da requisição, chamar o service e montar a resposta HTTP com o status definido. |
| Service | Executar as regras de negócio e coordenar repositories e integrações. |
| Repository | Acessar os dados persistidos por meio do ORM ou do cliente de banco. |

Abordagens a evitar:

- acesso direto ao mecanismo de persistência em services quando o módulo usa repositories;
- operações de arquivo e infraestrutura executadas no controller;
- validação manual no controller quando existe schema definido para a mesma entrada;
- regras de negócio implementadas na rota ou no middleware quando o módulo as mantém no service.

## TypeScript e módulos

Padrões recomendados:

- Tipar parâmetros e retornos de funções exportadas, entradas validadas, resultados de repositories e respostas.
- Usar os tipos inferidos dos schemas de validação quando o projeto define os contratos dessa forma, para manter tipo e validação alinhados.
- Preferir `unknown` a `any` para valores de origem desconhecida, como erros capturados e dados externos, e restringir o tipo antes do uso.
- Seguir o sistema de módulos da aplicação. Em módulos ES executados diretamente pelo Node.js, os imports relativos exigem a extensão do arquivo, conforme a convenção usada no projeto.
- Importar módulos nativos com o prefixo `node:`, como `node:fs`, quando o projeto adota essa forma.
- Usar `import type` para importações usadas somente como tipo quando o projeto exige essa distinção.

O Node.js pode executar arquivos TypeScript removendo as anotações de tipo, conforme a versão. Essa execução não verifica tipos e não aceita todas as construções do TypeScript. A verificação de tipos continua sendo feita pelo compilador do TypeScript ou pelo script equivalente do projeto.

Abordagem a evitar: desativar a verificação de tipos com `any`, `@ts-ignore` ou conversões forçadas para contornar um erro de tipagem sem corrigir a causa.

Obrigatório: não altere opções do `tsconfig`, regras de lint ou a versão do Node.js para fazer a compilação passar, salvo quando essa alteração fizer parte da solicitação.

## Validação de entradas

Padrão observado: contratos de entrada definidos por schemas de validação, com tipos inferidos, aplicados por middleware antes do controller.

Obrigatório:

- Valide no servidor o corpo, os parâmetros de caminho e os parâmetros de consulta usados pela operação, com o mecanismo de validação já adotado pelo módulo.
- A validação de formulários no frontend não substitui a validação no servidor.

Padrões recomendados:

- Use no restante do fluxo os dados produzidos pela validação, incluindo conversões e valores padrão definidos pelo schema.
- Rejeite ou descarte campos não previstos no contrato de entrada quando o schema do projeto adotar esse comportamento, para impedir que o cliente altere propriedades que não deveria controlar.
- Mantenha limites e obrigatoriedade equivalentes no backend e no formulário do frontend, quando ambos validarem o mesmo campo.

## Respostas e contratos HTTP

Obrigatório:

- Preserve contratos HTTP públicos existentes, incluindo caminhos, parâmetros, status e formato de resposta, salvo quando a alteração do contrato fizer parte da solicitação.
- Exponha na resposta somente os campos definidos pelo contrato do recurso.

Padrão recomendado: converta o registro persistido para o modelo de resposta no local adotado pelo módulo, como uma função de projeção ou mapeamento.

Abordagens a evitar:

- respostas que devolvem registros de persistência com relacionamentos internos, pois mudanças no carregamento alteram o contrato HTTP;
- exposição de propriedades internas que outras respostas do mesmo recurso removem;
- credencial, hash de senha ou segredo incluído em resposta;
- resposta em estrutura sem formato declarado, salvo exigência de compatibilidade.

O desenho de novos contratos, incluindo métodos, status e paginação, pertence à Skill [Desenho de APIs REST](../rest-api-design/SKILL.md). Siga também as convenções dos recursos existentes na aplicação.

## Tratamento de erros

Padrão observado: tratamento de exceções centralizado, com corpo de erro definido pelo projeto. Erros de validação podem incluir erros por campo.

Obrigatório:

- Use as classes de erro e o formato de resposta de erro já definidos pelo projeto.
- Encaminhe os erros dos handlers ao tratamento centralizado, seguindo o mecanismo do framework e da versão instalada.
- Em respostas de erro inesperado, devolva mensagem genérica e registre os detalhes no log.

No Express 5, handlers e middlewares que retornam promises rejeitadas encaminham o erro ao middleware de tratamento de erros. No Express 4, a rejeição de uma função assíncrona precisa ser encaminhada explicitamente, por exemplo com `try`/`catch` e `next(erro)` ou com o wrapper adotado pelo projeto. Confirme a versão instalada e siga a forma usada pelos handlers existentes.

Padrões recomendados:

- Registre o middleware de tratamento de erros depois das rotas, quando o framework depender dessa ordem.
- Converta situações previstas, como recurso inexistente, conflito de unicidade e falta de permissão, nos erros e status definidos pelo projeto.
- Trate a violação de restrição única como conflito quando essa situação for previsível e o projeto definir o status correspondente.
- Em falhas de integração externa, devolva ao cliente a mensagem prevista pelo contrato e registre os detalhes da falha no log.
- Trate o erro recebido em `catch` como `unknown` e verifique seu tipo antes de acessar propriedades.

Abordagens a evitar:

- exceções de situações previstas que escapam do contrato de erros e resultam em erro interno;
- mensagem de exceção interna ou stack trace devolvidos ao cliente;
- erro capturado e ignorado sem registro nem tratamento;
- promise iniciada sem `await` nem tratamento de rejeição. No Node.js, uma rejeição não tratada é elevada, por padrão, como exceção não capturada e pode encerrar o processo.

## Execução assíncrona

Padrões recomendados:

- Use `await` nas operações assíncronas cujo resultado ou falha afeta a resposta ou a consistência da operação.
- Execute em paralelo, com `Promise.all`, operações independentes entre si, quando a falha de qualquer uma delas deve interromper o conjunto. Quando cada falha precisar ser tratada separadamente, use `Promise.allSettled`.
- Defina tempo limite para chamadas a sistemas externos, seguindo a configuração do projeto.
- Evite operações síncronas custosas, como leitura síncrona de arquivos grandes ou processamento intensivo, durante o atendimento de requisições, porque elas bloqueiam o processamento das demais requisições.

## Persistência

Padrão observado: ORM com migrations próprias em aplicações TypeScript.

Obrigatório:

- Use o ORM ou o cliente de banco adotado pelo projeto e acesse os dados pelo componente que o módulo reserva para persistência.
- Registre alterações estruturais do banco com a ferramenta de migração adotada pelo projeto, no local usado por ele.
- Use consultas parametrizadas. Não monte consultas SQL concatenando valores recebidos na requisição.

Padrões recomendados:

- Selecione somente os campos necessários à operação quando o ORM permitir essa seleção.
- Carregue dados relacionados necessários a uma lista em consultas agrupadas. Consultas executadas para cada item aumentam o custo conforme o tamanho da lista.
- Avalie paginação quando a listagem puder crescer sem limite conhecido e o contrato permitir essa mudança.
- Garanta unicidade com restrição no banco, além de verificação prévia na aplicação, porque verificações concorrentes podem passar ao mesmo tempo.
- Preserve a inativação lógica quando o recurso a utiliza em vez de exclusão física.
- Não aplique migrations em bancos compartilhados ou de ambientes remotos sem autorização. Use os comandos definidos pelo projeto para gerar e aplicar migrations no ambiente de desenvolvimento.

Os detalhes de modelagem, PostgreSQL e desempenho de consultas pertencem às Skills de banco de dados indicadas em [Limites com outras Skills](#limites-com-outras-skills).

## Transações, concorrência e integrações

Padrões recomendados:

- Reúna em uma transação, com o mecanismo do ORM ou do cliente de banco, as gravações relacionadas quando uma falha parcial deixaria o estado inconsistente.
- Dentro da transação, execute as operações pelo cliente transacional fornecido pelo mecanismo, para que elas participem da mesma transação.
- Avalie o efeito de chamadas externas dentro de transações sobre a duração da transação e sobre a consistência.
- Trate efeitos colaterais que não podem ser desfeitos pelo banco, como envio de mensagens e gravação de arquivos. Quando um arquivo for gravado antes do registro e a gravação do registro falhar, remova o arquivo ou registre a pendência de limpeza.
- Use controle otimista ou pessimista quando houver concorrência relevante e o projeto adotar esse mecanismo.
- Gere números sequenciais por mecanismo que preserve unicidade sob concorrência. Evite calcular número de negócio pela contagem de registros.
- Coordene tarefas agendadas entre instâncias quando a execução duplicada causar efeito indevido.

Não aplique soluções complexas de transação, concorrência ou recuperação sem necessidade comprovada pela operação.

## Segurança

Obrigatório:

- Aplique a autorização no backend em cada operação que exija permissão, com o middleware ou a verificação adotada pelo projeto. A restrição de rotas no frontend controla a navegação e não substitui essa verificação.
- Quando os dados pertencem a uma empresa, organização ou outro titular, determine o escopo de acesso no servidor a partir do usuário autenticado ou de uma verificação de vínculo.
- Obtenha a autoria de uma operação a partir do usuário autenticado quando essa autoria representar quem executou a ação.
- Mantenha credenciais, segredos e chaves fora dos arquivos versionados e fora das respostas que não precisam desses valores.
- Armazene senhas com o mecanismo de hash de senhas adotado pelo projeto. Não armazene nem compare senhas em texto simples.
- Restrinja nomes de arquivos recebidos ao diretório previsto para o recurso, para impedir acesso a caminhos fora dele.

Abordagens a evitar:

- endpoints de anexos ou alterações sem a autorização aplicada às demais operações do recurso;
- escopo por titular definido apenas pelo filtro enviado pelo cliente;
- autoria recebida no corpo da requisição;
- endpoints públicos que devolvem dados cadastrais;
- consulta de chave ou segredo de integração autorizada somente por permissão de leitura;
- destino de chamada externa definido por dado recebido ou cadastrado sem restrição de destino;
- senhas, tokens ou dados sensíveis registrados em logs;
- configuração de CORS que libera qualquer origem em uma API que usa credenciais, quando o projeto não exige esse acesso.

A configuração de provedores de identidade com Spring Security e Keycloak pertence à Skill [Spring Security e Keycloak](../spring-security-keycloak/SKILL.md). Para outros mecanismos, siga a configuração adotada pela aplicação.

## Configuração

Padrões recomendados:

- Leia a configuração de variáveis de ambiente no módulo de configuração adotado pelo projeto.
- Valide as variáveis de ambiente obrigatórias na inicialização, com o mecanismo usado pelo projeto, para que a ausência de configuração seja detectada antes de atender requisições.
- Mantenha um arquivo de exemplo com os nomes das variáveis, sem valores secretos, quando o projeto usa esse arquivo.
- Não registre o conteúdo das variáveis de ambiente que contêm segredos.

## Testes

Padrão observado: testes de funções, schemas e cálculos com Vitest.

Padrões recomendados:

- Crie ou atualize testes para o comportamento alterado, seguindo a ferramenta e o tipo de teste usados no módulo.
- Teste regras de services com repositories simulados quando o módulo adota testes unitários.
- Teste os schemas de validação com entradas válidas e inválidas.
- Quando o comportamento depender do roteamento, dos middlewares, da serialização HTTP, da autorização ou do banco, avalie um teste de integração com as dependências já disponíveis no projeto.
- Verifique nos testes de endpoints as respostas de sucesso, de validação inválida, de recurso inexistente e de acesso não autorizado, quando aplicáveis.

A estratégia geral de testes pertence à Skill [Testes](../../engineering/testing/SKILL.md).

## Diretrizes

### Obrigatórias

- Siga o framework, a organização, as bibliotecas e as convenções da aplicação alterada.
- Mantenha as regras de negócio no service ou no componente usado pela aplicação para essa finalidade.
- Valide as entradas no servidor com o mecanismo de validação já usado no módulo.
- Encaminhe os erros ao tratamento centralizado e preserve o formato de erro do projeto.
- Aplique a autorização no backend em cada operação que exija permissão.
- Use consultas parametrizadas e registre alterações de esquema na ferramenta de migração do projeto.
- Preserve contratos HTTP públicos existentes, salvo quando a alteração do contrato fizer parte da solicitação.
- Mantenha segredos fora do código versionado, das respostas e dos logs.
- Crie ou atualize testes para o comportamento alterado, seguindo o tipo de teste usado no módulo.
- Execute a verificação de tipos, o lint, os testes e o build aplicáveis, e informe o que não foi executado e o motivo.

### Recomendações

- Mantenha o controller dedicado à leitura dos dados da requisição, à chamada do service e à montagem da resposta.
- Evite métodos extensos que acumulam validação, regras de negócio, acesso a dados e integrações.
- Remova imports sem uso, código comentado e código sem uso introduzidos pela alteração.
- Use nomes novos com a grafia correta e a convenção do módulo.
- Evite refatorações sem necessidade relacionada à tarefa ou a um risco relevante.

## Procedimento

1. Faça a inspeção inicial e escolha o recurso semelhante que servirá de referência local.
2. Aplique a precedência das orientações quando houver divergência.
3. Confirme o contrato HTTP, as regras de negócio e as permissões da operação.
4. Implemente seguindo a organização e o fluxo de requisição do módulo.
5. Inclua validação de entrada, autorização e tratamento de erros coerentes com o projeto.
6. Defina a resposta com os campos previstos no contrato.
7. Defina o limite transacional e o tratamento de falhas de integrações externas e de arquivos envolvidos na operação.
8. Quando o banco mudar, registre a migration no local usado pelo projeto.
9. Crie ou atualize os testes do comportamento alterado.
10. Revise responsabilidades dos componentes, dados expostos na resposta, consultas por item, promises sem tratamento e qualidade do código alterado.
11. Execute a verificação de tipos, o lint, os testes e o build.
12. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de schema de entrada com tipo inferido:

```ts
import { z } from 'zod';

export const criarCadastroSchema = z.object({
  nome: z.string().trim().min(1, 'Informe o nome').max(120),
  email: z.string().email('Informe um e-mail válido'),
});

export type CriarCadastroInput = z.infer<typeof criarCadastroSchema>;
```

A API do Zod depende da versão instalada. Use a forma compatível com a versão do projeto.

Exemplo fictício de controller que chama o service e devolve somente os campos do contrato:

```ts
import type { Request, Response } from 'express';
import { cadastroService } from './cadastro.service.js';
import type { CriarCadastroInput } from './cadastro.schema.js';

export const cadastroController = {
  async criar(req: Request, res: Response) {
    const dados: CriarCadastroInput = req.body;
    const cadastro = await cadastroService.criar(dados);

    res.status(201).json({
      id: cadastro.id,
      nome: cadastro.nome,
      email: cadastro.email,
    });
  },
};
```

O exemplo pressupõe que o middleware da rota validou o corpo e substituiu `req.body` pelos dados validados, e que os erros são encaminhados ao tratamento centralizado conforme a versão do Express. Se o middleware do projeto disponibilizar os dados validados em outro local, leia-os desse local. A extensão `.js` no import segue a convenção de módulos ES; use a forma adotada pelo projeto. O status 201 é ilustrativo e deve seguir o contrato do recurso.

Exemplo fictício de gravações relacionadas em uma transação:

```ts
interface ContatoInput {
  telefone: string;
}

export async function criarCadastroComContato(dados: CriarCadastroInput, contato: ContatoInput) {
  return prisma.$transaction(async (tx) => {
    const cadastro = await tx.cadastro.create({ data: dados });
    await tx.contato.create({ data: { ...contato, cadastroId: cadastro.id } });
    return cadastro;
  });
}
```

`prisma` representa o cliente do ORM do projeto. Use a API de transação do ORM ou do cliente de banco adotado.

## Validação

- A verificação de tipos conclui sem erros com o script definido no projeto, por exemplo `tsc --noEmit`.
- O lint conclui sem erros introduzidos pela alteração.
- Os testes do comportamento alterado passam.
- O build da aplicação conclui.
- As entradas inválidas são rejeitadas pelo mecanismo de validação do servidor, com o formato de erro do projeto.
- O endpoint novo ou alterado aplica a autorização exigida pela operação.
- A resposta HTTP contém somente os campos do contrato do recurso.
- Alterações de esquema estão registradas na ferramenta de migração do projeto.
- Nenhum segredo foi incluído em código, configuração versionada, resposta ou log.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Backend com Java e Spring Boot | [java-springboot](../java-springboot/SKILL.md) |
| Desenho de contratos de APIs REST | [rest-api-design](../rest-api-design/SKILL.md) |
| Estruturas e consultas com PostgreSQL | [postgresql](../../database/postgresql/SKILL.md) |
| Modelagem de dados | [database-modeling](../../database/database-modeling/SKILL.md) |
| Desempenho de consultas e índices | [database-performance](../../database/database-performance/SKILL.md) |
| Organização interna com Clean Architecture ou arquitetura hexagonal | [clean-architecture](../../architecture/clean-architecture/SKILL.md) |
| Arquitetura do sistema e comunicação entre módulos | [software-architecture](../../architecture/software-architecture/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |
| Frontend que consome a API | [react-typescript](../../frontend/react-typescript/SKILL.md) |
| Concepção e inicialização de novos projetos | [software-project-creation](../../boilerplate/software-project-creation/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado. Enquanto uma Skill especializada estiver pendente, siga as convenções da aplicação e a documentação oficial da tecnologia utilizada.

## Referências

- [Documentação oficial do Node.js](https://nodejs.org/docs/latest/api/)
- [TypeScript no Node.js](https://nodejs.org/api/typescript.html)
- [Módulos do TypeScript](https://www.typescriptlang.org/docs/handbook/modules/theory.html)
- [Tratamento de erros no Express](https://expressjs.com/en/guide/error-handling.html)
- [Migração para o Express 5](https://expressjs.com/en/guide/migrating-5.html)
- [Documentação do Zod](https://zod.dev/)
- [Documentação do Vitest](https://vitest.dev/guide/)
- [Java e Spring Boot](../java-springboot/SKILL.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
