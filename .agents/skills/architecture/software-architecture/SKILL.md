---
name: software-architecture
description: Orienta decisões, evolução, documentação e revisão da arquitetura de sistemas de software, incluindo divisão em aplicações, módulos e contextos, dependências entre eles, comunicação síncrona e por eventos, propriedade dos dados, integrações externas, processos assíncronos e unidades de implantação. Utilize ao avaliar estilos arquiteturais, estruturar um monólito modular, criar ou integrar módulos, definir fronteiras entre contextos, escolher a forma de comunicação entre partes do sistema, distribuir responsabilidades entre aplicações ou revisar decisões arquiteturais de um sistema existente.
---

# Arquitetura de software

## Objetivo

Definir, evoluir e revisar a arquitetura de um sistema: suas aplicações, módulos, contextos de negócio, dependências, formas de comunicação, propriedade dos dados e unidades de implantação, com complexidade proporcional às necessidades do sistema.

Esta Skill trata da arquitetura no nível do sistema. A organização interna de um módulo em camadas com Clean Architecture ou arquitetura hexagonal pertence à Skill [Clean Architecture](../clean-architecture/SKILL.md). O design de classes, funções e interfaces internas pertence à Skill [Design de software](../software-design/SKILL.md). A concepção e a inicialização de um projeto novo, incluindo a escolha inicial de arquitetura, seguem a Skill [Criação de projetos de software](../../boilerplate/software-project-creation/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Avaliação de estilos arquiteturais para um sistema ou para uma parte dele.
- Divisão do sistema em aplicações, módulos ou contextos de negócio.
- Criação de um novo módulo ou contexto.
- Definição das dependências permitidas entre módulos.
- Escolha da comunicação entre módulos, contextos ou aplicações: interfaces, eventos ou chamadas HTTP.
- Definição de contratos de eventos compartilhados entre módulos.
- Organização dos dados por contexto, como um schema por contexto.
- Fluxos que atravessam vários contextos, incluindo orquestração e compensação.
- Integração com sistemas externos e separação entre comunicação interna e externa.
- Localização de jobs e processamentos assíncronos.
- Separação entre frontend, backend e serviços intermediários.
- Registro de decisões arquiteturais.
- Revisão de violações das fronteiras definidas pelo sistema.

## Pré-requisitos e contexto

Antes de propor ou alterar a arquitetura:

1. Identifique as aplicações do repositório e a unidade de implantação de cada uma.
2. Identifique os módulos e contextos existentes, suas responsabilidades e os dados de que cada um é responsável.
3. Identifique as dependências permitidas entre módulos e se existe verificação automatizada dessas dependências.
4. Identifique como os módulos se comunicam: interfaces de aplicação, interfaces nomeadas, eventos ou chamadas HTTP.
5. Identifique a organização dos dados: um banco por aplicação, várias fontes de dados ou um banco com schema por contexto.
6. Identifique as integrações com sistemas externos.
7. Identifique os jobs e processamentos assíncronos e onde eles são executados.
8. Consulte a documentação de arquitetura e as decisões registradas, e confronte-as com a implementação.
9. Identifique os requisitos não funcionais relevantes, como volume, disponibilidade, segurança, escala e implantação.

Preserve a arquitetura e as convenções do sistema existente. Uma mudança de estilo arquitetural, de fronteiras entre módulos ou de forma de comunicação depende de decisão explícita.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e no módulo alterado.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Quando uma regra documentada do projeto divergir do código implementado, registre a divergência e considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra documentada.

Se o conflito envolver mudança arquitetural relevante, quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o sistema em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Estilos arquiteturais

| Abordagem | Quando considerar | Pontos de atenção |
| --- | --- | --- |
| Aplicação única em camadas | Poucos contextos de negócio, regras de complexidade moderada e fluxo previsível entre entrada, regras e persistência. | Contextos diferentes podem ficar misturados quando o sistema crescer. |
| Monólito modular | Vários contextos de negócio que se beneficiam de limites claros entre módulos em um único deploy. | Os limites precisam ser declarados e respeitados para manter o benefício da separação. |
| Microsserviços | Partes do sistema com necessidades independentes de escala, implantação ou equipe, quando o custo operacional for justificável. | Comunicação pela rede, consistência entre serviços, observabilidade e operação distribuída. |
| Arquitetura orientada a eventos | Fluxos assíncronos, integração desacoplada entre módulos ou necessidade de reagir a mudanças de estado. | Entrega repetida, ordem de processamento, falhas de consumidores e consistência eventual. |
| Backend for Frontend | Clientes diferentes, como web e mobile, com necessidades distintas de composição de dados. | Duplicação de lógica entre o serviço intermediário e o backend. |

Padrões recomendados:

- Escolha o estilo a partir dos contextos de negócio, das necessidades de implantação, da escala e da capacidade operacional.
- Comece pela estrutura mais simples que atenda aos requisitos conhecidos.
- Preserve o estilo adotado pelo sistema existente enquanto ele atender às necessidades da alteração.

Abordagem a evitar: microsserviços, mensageria ou unidades de implantação adicionais sem necessidade demonstrada pelo domínio, pela escala ou pela operação.

## Várias aplicações no mesmo repositório

Padrão observado: um repositório pode reunir aplicações em estágios diferentes, como API modular, aplicação organizada em camadas, processamento em lote, aplicação legada, jobs e conectores. Essas aplicações podem compartilhar bancos.

Padrões recomendados:

- Identifique a aplicação responsável pela funcionalidade alterada.
- Aplique a cada aplicação as convenções dela. Uma convenção de uma aplicação não se aplica automaticamente às demais.
- Identifique as versões de linguagem, framework e bibliotecas da aplicação alterada, pois elas podem diferir entre aplicações.
- Na manutenção de uma aplicação legada, preserve sua estrutura, suas versões e seus contratos.
- Quando uma aplicação nova substituir uma legada, mantenha a compatibilidade com os contratos usados pelos consumidores anteriores, salvo quando a alteração desses contratos fizer parte da solicitação.

## Limites entre contextos

Padrões recomendados:

- Defina cada módulo ou contexto em torno de uma capacidade de negócio coerente, com responsabilidade sobre seus dados e suas regras.
- Mantenha em um contexto as regras que pertencem aos seus conceitos.
- Evite que um contexto dependa de detalhes internos de outro.
- Evite dependências circulares entre módulos.
- Ao criar um novo contexto, siga o processo definido pelo projeto, como documentar o contexto antes de implementá-lo e registrá-lo na estrutura de build.

Ponto de revisão: contexto que concentra responsabilidades de vários conceitos de negócio sem relação entre si, ou responsabilidade dividida entre contextos sem definição de qual deles é o responsável.

## Monólito modular

Padrão observado: os contextos de negócio são separados em módulos de build, com nomes como `<contexto>` ou prefixos como `domain-<contexto>`, reunidos em um único deploy por um módulo de composição.

Com Spring Modulith:

- cada módulo pode declarar as dependências permitidas com `@ApplicationModule` e `allowedDependencies`;
- por padrão, o pacote-base do módulo é a API acessível por outros módulos, e os subpacotes são internos;
- pacotes adicionais destinados a outros módulos podem ser expostos com `@NamedInterface`;
- um teste de aplicação pode verificar a estrutura com `ApplicationModules.of(Application.class).verify()`;
- um módulo declarado como aberto permite acesso de outros módulos aos seus tipos internos, recurso indicado para migração gradual de código existente.

Padrões recomendados para monólitos modulares:

- Respeite as dependências permitidas ao adicionar uma dependência entre módulos.
- Consuma de outro módulo somente os pacotes expostos por sua API pública ou por interface nomeada.
- Não dependa de pacotes de infraestrutura de outro módulo.
- Exponha em interfaces nomeadas somente os tipos necessários aos consumidores.
- Mantenha no módulo de composição somente a inicialização e a configuração que reúnem os módulos, sem regras de negócio.
- Mantenha o teste de verificação da estrutura dos módulos, quando o projeto o possui.
- Ao acrescentar um módulo, registre-o na estrutura de build e no módulo de composição, seguindo os módulos existentes.

Pontos de revisão:

- dependência de um pacote de infraestrutura de outro módulo;
- interface nomeada que expõe mais tipos do que os consumidores precisam;
- documentação interna desatualizada em relação aos módulos existentes.

## Comunicação entre módulos e aplicações

Padrões observados:

| Forma | Uso observado |
| --- | --- |
| Interfaces de aplicação | Comunicação síncrona entre contextos de um monólito modular, quando o chamador precisa do resultado imediatamente. |
| Eventos | Reação de outros módulos a uma mudança de estado, como registro de auditoria, sem que o produtor conheça os consumidores. |
| Chamadas HTTP entre aplicações | Um módulo de processamento separado chama a API de negócio por cliente HTTP, obtendo token do provedor de identidade. |
| Clientes HTTP para sistemas externos | Integração com provedor de identidade e serviços de terceiros. |

Padrões recomendados:

- Use a forma de comunicação interna já adotada pelo projeto.
- Em monólitos modulares que adotam interfaces de aplicação e eventos, mantenha a comunicação interna por esses mecanismos e restrinja clientes HTTP às integrações com sistemas externos.
- Use chamada síncrona quando o fluxo precisar do resultado para continuar.
- Use eventos quando outros módulos precisarem reagir a um fato ocorrido e o produtor não precisar conhecer os consumidores nem aguardar o resultado deles.
- Quando um processamento separado depender da API de outra aplicação, considere a disponibilidade dessa API e a duplicação de contratos entre as aplicações.

Abordagem a evitar: introduzir chamadas HTTP entre módulos do mesmo processo quando o projeto define comunicação interna por interfaces ou eventos.

## Eventos

Padrões observados em aplicações com Spring Modulith:

- serviços publicam eventos por uma port de publicação;
- consumidores usam `@ApplicationModuleListener`;
- contratos de eventos usados por outros módulos ficam em módulos próprios, como `<contexto>-events`, contendo os tipos compartilhados;
- a auditoria consome eventos sem depender da implementação dos produtores;
- o registro de publicação de eventos é persistido em tabela criada por migration;
- a configuração pode republicar eventos pendentes ao reiniciar a aplicação, com `spring.modulith.events.republish-outstanding-events-on-restart: true`.

Comportamento do Spring Modulith, conforme a documentação oficial:

- `@ApplicationModuleListener` combina execução assíncrona, nova transação e execução após a confirmação da transação que publicou o evento;
- o registro de publicação grava, na transação original, uma entrada para cada listener transacional e a marca como concluída quando o listener termina com sucesso;
- quando o listener falha, a entrada permanece incompleta e pode ser reenviada;
- a publicação síncrona de eventos mantém os listeners na mesma transação do publicador, o que amplia a fronteira dessa transação.

Padrões recomendados:

- Coloque eventos consumidos por outros módulos no módulo de eventos correspondente, quando essa separação existir.
- Mantenha nos contratos de eventos somente os dados necessários aos consumidores.
- Evite que produtores dependam dos módulos consumidores.
- Prepare os consumidores para reprocessamento quando a configuração republicar eventos pendentes, tornando o tratamento seguro para execução repetida.
- Preserve a compatibilidade dos eventos consumidos por outros módulos. Mudanças que quebrem esses contratos exigem confirmação.
- Preserve a execução das migrations das tabelas de publicação de eventos quando elas fizerem parte do changelog.

## Propriedade dos dados

Padrões observados:

- um banco com schema para cada contexto, com referências entre contextos armazenadas como identificadores;
- várias fontes de dados na mesma aplicação, separadas por finalidade;
- banco acessado pela aplicação responsável pelos dados, enquanto outros processamentos consomem esses dados pela API.

Padrões recomendados:

- Defina qual contexto é responsável por cada conjunto de dados.
- Coloque cada tabela no schema do contexto responsável, quando o banco usa schema por contexto.
- Evite que um contexto altere diretamente tabelas de outro contexto quando a arquitetura define acesso por interfaces ou eventos.
- Quando referências entre contextos forem armazenadas como identificadores sem chave estrangeira, defina como a aplicação trata referências a registros inexistentes ou inativos.
- Mantenha as migrations de cada módulo junto ao módulo correspondente quando o projeto organiza as migrations por módulo.

Os detalhes de modelagem pertencem à Skill [Modelagem de dados](../../database/database-modeling/SKILL.md).

## Fluxos entre contextos

Padrão observado: orquestração de fluxos entre contextos, com compensação em caso de falha.

Padrões recomendados:

- Defina qual componente coordena o fluxo que atravessa contextos.
- Defina o estado de cada etapa quando o fluxo puder ficar incompleto.
- Defina compensação, nova tentativa ou registro de pendência para falhas parciais.
- Verifique em qual transação uma compensação será persistida, pois uma exceção pode marcar a transação compartilhada para rollback.
- Trate efeitos em sistemas externos que não são desfeitos pelo rollback do banco.
- Cubra com testes as etapas e as compensações do fluxo.

Use a estratégia mais simples que preserve a consistência exigida pela regra. Os detalhes de transações e compensações em Java e Spring Boot estão em [transações, concorrência e integrações](../../backend/java-springboot/references/transacoes-concorrencia-e-integracoes.md).

## Jobs e processamento assíncrono

Padrões observados:

- jobs agendados no módulo responsável pelo contexto;
- jobs em um módulo de processamento separado que chama a API por cliente HTTP;
- processamento em lote organizado por job e por etapa.

Padrões recomendados:

- Mantenha o job no local adotado pelo projeto para jobs do mesmo tipo.
- Quando o job puder rodar em mais de uma instância e a execução duplicada causar efeito indevido, avalie a coordenação entre instâncias com o mecanismo adotado pelo projeto.
- Mantenha a separação por etapas dos jobs que já seguem essa organização.

## Frontend e backend

Padrões observados:

- aplicações de frontend que consomem a API por serviços HTTP por recurso;
- pacotes compartilhados entre aplicações de frontend;
- restrição de rotas no frontend por papéis.

Padrões recomendados:

- Aplique a autorização no servidor para operações que exigem permissão. A restrição de navegação no frontend não substitui essa verificação.
- Mantenha regras de negócio equivalentes no backend e no frontend quando ambos precisarem aplicá-las.
- Defina os contratos entre frontend e backend, incluindo formato de erros e compatibilidade.
- Considere um Backend for Frontend somente quando clientes diferentes tiverem necessidades distintas de composição de dados.

## Segurança nas fronteiras

Padrões recomendados:

- Defina quais pontos de entrada exigem autenticação e autorização.
- Proteja rotas internas e endpoints de monitoramento conforme a permissão exigida pela operação.
- Restrinja a exposição de APIs sem autenticação ao ambiente previsto.
- Mantenha segredos fora dos arquivos versionados.
- Restrinja destinos de chamadas externas quando o destino vier de dados cadastrados.

A configuração de autenticação e autorização com Spring Security e Keycloak pertence à Skill [Spring Security e Keycloak](../../backend/spring-security-keycloak/SKILL.md).

## Documentação da arquitetura

Padrões recomendados:

- Registre decisões arquiteturais relevantes em registros curtos de decisão, com contexto, decisão, alternativas consideradas e consequências.
- Mantenha a documentação de arquitetura coerente com os módulos e as dependências existentes.
- Confira a documentação com o código antes de usá-la como descrição da arquitetura atual.
- Use diagramas quando ajudarem a mostrar aplicações, módulos e comunicação. O modelo C4 organiza diagramas em níveis de contexto do sistema, contêineres, componentes e código; use o nível adequado à informação apresentada.
- Crie somente a documentação necessária ao sistema.

## Evolução da arquitetura

Padrões recomendados:

- Evolua a arquitetura de forma incremental, preservando contratos e comportamento existentes.
- Extraia serviços independentes somente quando houver fronteira clara e necessidade de implantação, escala ou equipe independentes.
- Ao migrar uma estrutura, registre o estado da migração e mantenha a documentação atualizada.
- Apresente mudanças arquiteturais relevantes para confirmação antes de implementá-las.

## Diretrizes

### Obrigatórias

- Siga a arquitetura, as fronteiras e as dependências permitidas do sistema existente.
- Não altere o estilo arquitetural, as fronteiras entre módulos ou a forma de comunicação entre eles sem decisão explícita.
- Em monólitos modulares, não dependa de pacotes de infraestrutura de outro módulo e consuma somente as interfaces expostas.
- Preserve contratos públicos e contratos de eventos usados por outros módulos, salvo quando a alteração fizer parte da solicitação.
- Aplique autorização no servidor para operações que exigem permissão.
- Apresente mudanças arquiteturais relevantes para confirmação antes de implementá-las.
- Execute as validações aplicáveis, incluindo a verificação da estrutura dos módulos quando existir, e informe o que não foi executado e o motivo.

### Recomendações

- Mantenha a arquitetura proporcional às necessidades do sistema.
- Defina o contexto responsável por cada conjunto de dados e por cada regra.
- Use eventos para reações desacopladas e chamadas síncronas quando o resultado for necessário para continuar.
- Prepare consumidores de eventos para reprocessamento.
- Registre decisões arquiteturais relevantes e mantenha a documentação coerente com a implementação.

## Procedimento

1. Identifique as aplicações, os módulos, os contextos e as unidades de implantação envolvidos.
2. Identifique as dependências permitidas, as formas de comunicação e a propriedade dos dados.
3. Consulte a documentação de arquitetura e confronte-a com a implementação.
4. Aplique a precedência das orientações quando houver divergência.
5. Defina o contexto responsável pela alteração e as dependências necessárias.
6. Defina a forma de comunicação com outros módulos ou sistemas.
7. Quando a alteração envolver mudança arquitetural relevante, apresente a proposta e solicite confirmação.
8. Implemente respeitando as fronteiras e os contratos existentes.
9. Atualize a documentação e registre as decisões relevantes.
10. Execute os testes, o build e a verificação da estrutura dos módulos, e informe o resultado e as pendências.

## Exemplos

Exemplo fictício de declaração das dependências permitidas de um módulo com Spring Modulith:

```java
@ApplicationModule(allowedDependencies = {"cadastro", "cadastro-events"})
package com.exemplo.notificacao;
```

Esse arquivo `package-info.java` permite que o módulo `notificacao` dependa dos módulos `cadastro` e `cadastro-events`. Siga os nomes e a lista de dependências definidos pelo projeto.

Exemplo fictício de consumidor de evento:

```java
@Component
@RequiredArgsConstructor
class RegistroAuditoria {

    private final AuditoriaService auditoria;

    @ApplicationModuleListener
    void aoRegistrarCadastro(CadastroRegistrado evento) {
        auditoria.registrar(evento.cadastroId(), evento.ocorridoEm());
    }
}
```

O consumidor pertence ao módulo de auditoria e depende somente do contrato do evento. O tratamento deve aceitar reprocessamento do mesmo evento.

Exemplo fictício de diagrama de comunicação entre módulos:

```mermaid
flowchart LR
    Cliente[Cliente HTTP] --> Cadastro
    subgraph Aplicacao[Aplicação implantada]
        Cadastro[Módulo de cadastro]
        Eventos[Contratos de eventos]
        Auditoria[Módulo de auditoria]
        Cadastro -->|publica| Eventos
        Auditoria -->|consome| Eventos
    end
    Cadastro -->|HTTP| Identidade[Provedor de identidade]
```

Exemplo fictício de registro de decisão arquitetural:

> **Contexto:** o sistema possui vários contextos de negócio que compartilham implantação e banco de dados.
> **Decisão:** manter um monólito modular, com um módulo por contexto, dependências declaradas e comunicação interna por interfaces de aplicação e eventos.
> **Alternativas consideradas:** microsserviços independentes.
> **Consequências:** implantação única e verificação das dependências por teste; a extração de um serviço independente fica possível quando houver necessidade de escala ou implantação própria.

## Validação

- A alteração respeita a arquitetura e as fronteiras do sistema.
- As dependências entre módulos respeitam as dependências permitidas.
- Nenhum módulo depende de pacotes de infraestrutura de outro módulo.
- A comunicação entre módulos usa os mecanismos adotados pelo projeto.
- Contratos de eventos e contratos públicos foram preservados.
- Cada conjunto de dados alterado permanece sob o contexto responsável.
- Fluxos entre contextos tratam falhas parciais conforme a consistência exigida.
- A autorização das operações expostas é aplicada no servidor.
- O teste de verificação da estrutura dos módulos passa, quando existir.
- Os testes e o build das aplicações afetadas passam.
- A documentação de arquitetura permanece coerente com a implementação.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Organização interna de um módulo com Clean Architecture ou arquitetura hexagonal | [clean-architecture](../clean-architecture/SKILL.md) |
| Design de classes, funções e interfaces internas | [software-design](../software-design/SKILL.md) |
| Concepção e inicialização de novos projetos | [software-project-creation](../../boilerplate/software-project-creation/SKILL.md) |
| Implementação em backend Java com Spring Boot | [java-springboot](../../backend/java-springboot/SKILL.md) |
| Implementação em backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md) |
| Autenticação e autorização com Spring Security e Keycloak | [spring-security-keycloak](../../backend/spring-security-keycloak/SKILL.md) |
| Contratos de APIs REST | [rest-api-design](../../backend/rest-api-design/SKILL.md) |
| Modelagem de dados e organização por schema | [database-modeling](../../database/database-modeling/SKILL.md) |
| Documentação técnica | [technical-documentation](../../engineering/technical-documentation/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Spring Modulith: fundamentos e módulos de aplicação](https://docs.spring.io/spring-modulith/reference/fundamentals.html)
- [Spring Modulith: eventos](https://docs.spring.io/spring-modulith/reference/events.html)
- [Modelo C4](https://c4model.com/)
- [Arquitetura e convenções no Java e Spring Boot: módulos por contexto e Spring Modulith](../../backend/java-springboot/references/arquitetura-e-convencoes.md#14-módulos-por-contexto-e-spring-modulith)
- [Transações, concorrência e integrações externas](../../backend/java-springboot/references/transacoes-concorrencia-e-integracoes.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
