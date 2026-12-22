---
name: technical-documentation
description: Orienta a criação, a atualização, a organização e a revisão de documentação técnica de software, como README, guias de configuração e execução, documentação de arquitetura, registros de decisões arquiteturais, documentação de contratos de API, documentação de módulos, guias de desenvolvimento, notas de versão e comentários de código. Utilize ao documentar um projeto ou uma funcionalidade, atualizar documentação afetada por uma alteração, verificar divergências entre documentação e implementação, revisar links e exemplos ou avaliar se a documentação existente é suficiente e coerente.
---

# Documentação técnica

## Objetivo

Produzir e manter documentação técnica clara, proporcional ao projeto e coerente com a implementação, para que pessoas e agentes consigam entender, configurar, executar, usar e evoluir o software.

Esta Skill trata da escrita, da organização e da manutenção da documentação técnica. O conteúdo das decisões de arquitetura pertence à Skill [Arquitetura de software](../../architecture/software-architecture/SKILL.md). A documentação de contratos de APIs REST segue também a Skill [Desenho de APIs REST](../../backend/rest-api-design/SKILL.md). A documentação das próprias Skills desta biblioteca segue os [padrões da biblioteca](../../comum/standards.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Criação do `README.md` de um projeto ou módulo.
- Escrita de guias de configuração do ambiente, execução, testes e implantação.
- Documentação de arquitetura, módulos e integrações.
- Registro de decisões arquiteturais.
- Documentação de contratos de API e de eventos.
- Documentação de configuração por variáveis de ambiente.
- Atualização da documentação afetada por uma alteração de código.
- Verificação de divergências entre documentação e implementação.
- Revisão de links, comandos e exemplos da documentação.
- Escrita de comentários em código.
- Escrita de notas de versão ou de descrição de alterações, quando o projeto as mantém.

## Pré-requisitos e contexto

Antes de escrever ou atualizar documentação:

1. Identifique o público da documentação, como pessoas que desenvolvem, operam ou consomem o sistema.
2. Identifique a documentação existente e sua organização.
3. Identifique as convenções de idioma, formato e localização da documentação do projeto.
4. Confira no código, na configuração e nos scripts o comportamento que será documentado.
5. Identifique os comandos reais de instalação, execução, teste e build.
6. Identifique as variáveis de ambiente e as configurações necessárias, sem copiar valores secretos.
7. Identifique se a documentação é gerada a partir do código, como especificações de API ou documentação de módulos.
8. Identifique informações confidenciais que não podem aparecer na documentação.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Quando uma regra documentada do projeto divergir do código implementado, registre a divergência e considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra documentada.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o contexto em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Proporção e finalidade

Padrões recomendados:

- Crie somente a documentação necessária ao porte e ao uso do projeto.
- Defina a finalidade e o público de cada documento.
- Evite repetir o mesmo conteúdo em vários documentos. Mantenha a informação em um local e use links nos demais.
- Remova ou atualize documentação que deixou de corresponder ao projeto, quando isso fizer parte da solicitação.

Abordagens a evitar:

- documentos vazios criados apenas para completar uma estrutura;
- documentação que descreve funcionalidades planejadas como se já existissem, sem indicar que são previstas.

## Tipos de documentação

| Documento | Conteúdo esperado |
| --- | --- |
| `README.md` | Finalidade do projeto, pré-requisitos, configuração, execução, testes e links para a documentação complementar. |
| Guia de configuração do ambiente | Dependências, versões necessárias, variáveis de ambiente, serviços externos e passos de preparação. |
| Guia de execução e testes | Comandos para iniciar a aplicação, executar testes, verificar tipos, executar lint e gerar o build. |
| Documento de arquitetura | Aplicações, módulos, responsabilidades, dependências, comunicação, dados e implantação. |
| Registro de decisão arquitetural | Contexto, decisão, alternativas consideradas e consequências. |
| Documentação de contrato de API | Operações, parâmetros, corpos, respostas de sucesso e de erro, autenticação e exemplos. |
| Documentação de eventos | Eventos publicados, dados, produtores, consumidores e regras de compatibilidade. |
| Guia de desenvolvimento | Convenções, organização do código e fluxo de contribuição adotados pelo projeto. |
| Notas de versão | Alterações relevantes de uma versão, incluindo mudanças incompatíveis. |

Use os tipos que o projeto adota ou que atendem a uma necessidade concreta.

## README e configuração

Padrões recomendados:

- Descreva a finalidade do projeto em poucas frases.
- Liste os pré-requisitos com as versões exigidas, quando confirmadas.
- Informe os comandos de instalação, execução, teste e build exatamente como definidos no projeto.
- Informe o diretório a partir do qual cada comando deve ser executado, quando isso afetar o resultado.
- Liste as variáveis de ambiente necessárias, com finalidade e indicação de obrigatoriedade.
- Mantenha um arquivo de exemplo com os nomes das variáveis, sem valores secretos, quando o projeto usa esse arquivo.
- Informe como acessar a aplicação e a documentação da API depois da inicialização, quando aplicável.
- Aponte para documentos complementares por links relativos.

Obrigatório: não inclua credenciais, tokens, chaves, senhas ou outros segredos na documentação nem nos arquivos de exemplo.

## Coerência com a implementação

Obrigatório: mantenha a documentação coerente com a implementação.

Padrões recomendados:

- Confira comandos, caminhos, versões, endpoints e nomes com os arquivos do projeto antes de documentá-los.
- Atualize a documentação afetada junto com a alteração de código, configuração ou contrato.
- Ao encontrar divergência entre documentação e implementação, registre-a. Corrija a documentação quando a correção fizer parte da solicitação.

Divergências que podem ocorrer:

- documentação que cita diretórios ausentes da estrutura atual;
- regra que descreve uma mudança de estrutura como pendente quando ela já foi concluída;
- documentação que informa versão de biblioteca diferente da declarada no build;
- regra de testes que menciona tipos de teste ausentes do código;
- documentação de integração que descreve somente parte das implementações existentes;
- documentação de contrato que difere das respostas da API.

## Documentação de arquitetura e decisões

Padrões recomendados:

- Descreva os módulos e contextos existentes, suas responsabilidades e as dependências entre eles.
- Descreva a forma de comunicação entre módulos e com sistemas externos.
- Use diagramas quando ajudarem a mostrar estrutura, comunicação ou fluxo.
- Registre decisões arquiteturais relevantes em registros curtos, com contexto, decisão, alternativas consideradas e consequências.
- Indique o estado das decisões, como proposta, aceita ou substituída, quando o projeto usa esse controle.
- Registre o estado de migrações em andamento e atualize-o quando o estado mudar.

## Documentação de contratos

Padrões recomendados:

- Mantenha a documentação do contrato, como a especificação OpenAPI, coerente com a implementação.
- Documente parâmetros, corpos, respostas de sucesso, respostas de erro e requisitos de autenticação de cada operação.
- Documente eventos consumidos por outros módulos, com seus dados e regras de compatibilidade.
- Indique mudanças incompatíveis e a estratégia de transição.
- Quando a documentação for gerada a partir do código, altere a origem da geração, como anotações ou definições, em vez de editar somente o resultado gerado.
- Use exemplos com dados fictícios, sem dados pessoais reais nem credenciais.

## Escrita

Padrões recomendados:

- Escreva no idioma adotado pela documentação do projeto.
- Use frases diretas e termos consistentes para o mesmo conceito.
- Organize o conteúdo com títulos que permitam localizar a informação.
- Use listas para passos e tabelas para comparações e referências.
- Identifique a linguagem dos blocos de código.
- Explique pré-requisitos e efeitos de comandos que alteram dados ou ambiente.
- Diferencie requisitos, decisões confirmadas, premissas e pendências quando a documentação registrar planejamento.

## Comentários no código

Padrões recomendados:

- Use comentários para explicar decisões que o código não expressa, como motivo de uma regra ou limitação de uma integração.
- Evite comentários que apenas repetem o código.
- Evite deixar trechos de código comentados dentro de fluxos ativos.
- Atualize comentários quando o comportamento descrito mudar.
- Documente APIs públicas com o formato de documentação adotado pela linguagem, quando o projeto usa esse formato.

## Links e referências

Padrões recomendados:

- Use links relativos para arquivos do mesmo repositório.
- Confirme que os arquivos e as âncoras referenciados existem.
- Referencie documentação oficial para detalhes de tecnologias sujeitos a mudanças.
- Depois de mover ou renomear arquivos, atualize os links que apontam para eles.

## Diretrizes

### Obrigatórias

- Mantenha a documentação coerente com a implementação.
- Documente comandos, caminhos, versões e contratos conforme definidos no projeto.
- Não inclua segredos, credenciais ou dados pessoais reais na documentação nem nos exemplos.
- Siga a política de confidencialidade em toda documentação produzida.
- Confirme que links relativos e âncoras apontam para destinos existentes.
- Registre divergências encontradas entre documentação e implementação quando a correção não fizer parte da solicitação.

### Recomendações

- Crie documentação proporcional à necessidade do projeto.
- Escreva para o público do documento, com linguagem clara e termos consistentes.
- Atualize a documentação junto com as alterações que ela descreve.
- Use comentários para explicar decisões.
- Evite duplicar conteúdo entre documentos.

## Procedimento

1. Identifique o objetivo, o público e o tipo de documentação.
2. Localize a documentação existente e as convenções do projeto.
3. Confira no código e na configuração as informações que serão documentadas.
4. Aplique a precedência das orientações quando houver divergência.
5. Escreva ou atualize o conteúdo.
6. Verifique comandos, exemplos, links e âncoras.
7. Verifique se há segredos ou dados sensíveis.
8. Verifique a coerência com a implementação.
9. Informe o que foi documentado, as divergências encontradas e as pendências.

## Exemplos

Exemplo fictício de estrutura de `README.md`:

```markdown
# Serviço de cadastros

API para registro e consulta de cadastros.

## Pré-requisitos

- Java 21
- PostgreSQL 16

## Configuração

Copie `.env.example` e preencha as variáveis no ambiente local.

| Variável | Finalidade | Obrigatória |
| --- | --- | --- |
| `APP_DB_URL` | Endereço do banco de dados | Sim |
| `APP_DB_USER` | Usuário do banco de dados | Sim |
| `APP_DB_PASSWORD` | Senha do banco de dados | Sim |

## Execução

Na pasta `backend`:

    ./mvnw -pl api -am spring-boot:run

## Testes

    ./mvnw test
```

O arquivo de exemplo lista os nomes das variáveis sem valores secretos.

Exemplo fictício de registro de decisão arquitetural:

> # Separação dos dados por contexto
>
> **Estado:** aceita
>
> **Contexto:** os contextos de negócio compartilham um banco de dados e precisam de limites claros sobre os dados.
>
> **Decisão:** usar um schema para cada contexto, com referências entre contextos armazenadas como identificadores.
>
> **Alternativas consideradas:** um banco separado para cada contexto; um único schema compartilhado.
>
> **Consequências:** cada contexto controla suas tabelas; a consistência das referências entre contextos depende da aplicação.

Exemplo fictício de comentário que explica uma decisão:

```java
// A compensação usa uma transação própria para ser confirmada
// mesmo quando a transação da operação original é desfeita.
```

## Validação

- A documentação descreve o comportamento, os comandos e a configuração existentes.
- Os comandos documentados correspondem aos scripts e às ferramentas do projeto.
- Os exemplos usam dados fictícios.
- Nenhum segredo ou dado pessoal real aparece na documentação.
- Links relativos e âncoras apontam para destinos existentes.
- A documentação afetada por alterações foi atualizada, ou as divergências foram informadas.
- Não foram criados documentos vazios.
- A documentação segue o idioma e as convenções do projeto.
- A documentação respeita a política de confidencialidade.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Documentação de contratos de APIs REST | [rest-api-design](../../backend/rest-api-design/SKILL.md#documentação-do-contrato) |
| Decisões e documentação de arquitetura | [software-architecture](../../architecture/software-architecture/SKILL.md#documentação-da-arquitetura) |
| Documentação na criação de novos projetos | [software-project-creation](../../boilerplate/software-project-creation/SKILL.md) |
| Comentários e qualidade do código | [software-design](../../architecture/software-design/SKILL.md) |
| Revisão de documentação alterada | [code-review](../code-review/SKILL.md) |
| Documentação das Skills desta biblioteca | [Padrões da biblioteca](../../comum/standards.md) |
| Mensagens de commit e descrições de pull request | [git-workflow](../git-workflow/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Especificação OpenAPI](https://spec.openapis.org/oas/latest.html)
- [Modelo C4](https://c4model.com/)
- [Guia do Markdown](https://www.markdownguide.org/basic-syntax/)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
