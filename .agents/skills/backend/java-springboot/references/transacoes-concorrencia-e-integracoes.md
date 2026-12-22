# Transações, concorrência e integrações externas

Referência da Skill [java-springboot](../SKILL.md).

As orientações desta referência distinguem padrões observados, padrões recomendados e abordagens a evitar. A anotação e o tratamento de falha já usados pelo módulo têm precedência sobre uma forma observada em outro contexto.

Não aplique soluções complexas de transação, concorrência ou recuperação sem necessidade comprovada pela operação.

## 1. Delimitação das transações

### 1.1 Anotações observadas

Padrão observado:

| Anotação | Origem |
| --- | --- |
| `@Transactional(rollbackOn = Throwable.class)` | `jakarta.transaction.Transactional` |
| `@Transactional(rollbackFor = Throwable.class)` | `org.springframework.transaction.annotation.Transactional` |

As duas formas declaram rollback para `Throwable`, incluindo exceções verificadas.

Padrão recomendado: use a anotação e o atributo de rollback adotados pelo módulo alterado. Métodos de validação podem declarar exceções verificadas, como `throws ValidatorException`, que participam do rollback quando propagadas e quando o rollback inclui `Throwable`.

Padrão recomendado: defina a fronteira transacional no componente que coordena a operação, normalmente o service ou o serviço de aplicação. Evite transações que abranjam trabalho sem relação com as gravações da operação.

### 1.2 Operações com várias gravações

Padrão recomendado: defina o limite da transação para que as gravações de uma mesma operação sejam confirmadas ou desfeitas juntas.

Padrão observado: operações de escrita de cadastros, como `register`, `update`, `ativarById` e `inativarById`, são transacionais. A ativação de um registro pode também alterar registros relacionados por outro service; a transação do método chamador mantém essas gravações juntas quando os métodos participam da mesma transação.

Abordagem a evitar: remover um registro e seus arquivos relacionados sem delimitação transacional quando as gravações no banco precisam ser consistentes entre si. A remoção de arquivos no sistema de arquivos não é desfeita pelo rollback do banco; trate esse efeito conforme a seção [Efeitos colaterais não reversíveis](#43-efeitos-colaterais-não-reversíveis).

### 1.3 Leituras transacionais

Padrão observado, como variação: alguns services aplicam `@Transactional` em leituras, como `getAll` e `getById`, enquanto outros aplicam a anotação somente nas escritas.

Ao alterar uma leitura, siga a convenção do service correspondente.

### 1.4 Propagação em listeners

Padrão observado: listeners de eventos, como os de auditoria e de fluxos de entrada de cadastro, podem combinar `@ApplicationModuleListener` com `@Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Throwable.class)`.

Padrão recomendado: em listeners novos, siga a propagação usada pelos listeners existentes do mesmo tipo.

### 1.5 Sessão durante a resposta

Padrão observado: `spring.jpa.open-in-view` pode estar habilitado ou desabilitado conforme a aplicação.

Padrão recomendado: carregue na consulta ou no service os dados necessários à resposta, para que a montagem da resposta independa da sessão aberta durante a serialização. Preserve a configuração de `open-in-view` do projeto, salvo quando sua alteração fizer parte da solicitação.

## 2. Compensação dentro de transação

Padrão observado: um orquestrador anotado com `@Transactional(rollbackFor = Throwable.class)` executa várias gravações dentro de um bloco `try`, como confirmar uma reserva, registrar movimentação, atualizar status e publicar evento. No `catch`, executa compensação, como liberar a reserva, marcar a operação como reprovada e publicar evento de reprovação.

Os services chamados por esse orquestrador também podem ser transacionais e participar da mesma transação.

Quando uma operação transacional chamada dentro do bloco `try` lança uma exceção de runtime, o Spring pode marcar a transação compartilhada como somente rollback. A compensação executada no `catch` participa dessa mesma transação e pode ser desfeita junto com ela.

Padrão recomendado: ao implementar compensação de gravações, verifique em qual transação ela será persistida e cubra o caminho de falha com teste. Quando a compensação precisar ser confirmada independentemente da falha, avalie executá-la em transação separada, por exemplo com `Propagation.REQUIRES_NEW`, se esse comportamento for compatível com o projeto. Teste as etapas e as compensações desses fluxos.

## 3. Concorrência

### 3.1 Controle otimista

Padrão observado: `@Version` em entidades com coluna de versão.

Padrão recomendado: use `@Version` quando a entidade pertencer a um conjunto que já adota controle otimista ou quando atualizações concorrentes do mesmo registro precisarem ser detectadas. Preserve a coluna de versão durante atualizações e no mapeamento de entrada. O mapper pode ignorar a versão ao criar a entidade a partir dos dados de entrada.

Se o conflito de versão precisar de uma resposta própria, trate `OptimisticLockException`, `ObjectOptimisticLockingFailureException` ou `StaleObjectStateException` de acordo com o contrato de erros do projeto. Se o projeto não define esse tratamento, apresente a necessidade antes de alterar o contrato de erros.

### 3.2 Controle pessimista

O controle pessimista bloqueia o registro durante a transação, por exemplo com `@Lock(LockModeType.PESSIMISTIC_WRITE)` em método de repositório Spring Data.

Padrão recomendado: considere o controle pessimista somente quando houver contenção comprovada sobre o mesmo registro e o controle otimista não atender à regra, como em atualização de saldo ou reserva que não pode aceitar conflito detectado depois da leitura.

O bloqueio mantém recursos do banco durante a transação. Mantenha a transação curta e não inclua chamadas externas enquanto o bloqueio estiver ativo. Use o mecanismo já adotado pelo projeto quando existir. Não introduza bloqueio pessimista em operações sem concorrência relevante.

### 3.3 Unicidade

Padrão observado:

- verificação prévia no service, como consulta de existência do documento, com `ConflictException` ou `BadRequestException` em caso de duplicidade;
- restrição única no banco;
- conversão da violação pelo handler, que reconhece o estado SQL `23505` e responde com o status e a mensagem definidos para a constraint.

Padrão recomendado: quando a regra exigir unicidade, mantenha a restrição correspondente no banco. A verificação prévia informa o conflito no fluxo normal, e a restrição do banco cobre inserções concorrentes. Trate a violação da restrição com o status e a mensagem definidos pelo contrato de erros do projeto.

### 3.4 Numeração sequencial

Abordagem a evitar: calcular o próximo número de negócio com uma contagem de registros, como `repository.countBy...`. Criações concorrentes podem calcular o mesmo valor, e exclusões podem alterar a contagem.

Padrão recomendado: gere números sequenciais de negócio por um mecanismo que preserve a unicidade sob concorrência, compatível com o banco e com as convenções do projeto, como sequência do banco ou restrição de unicidade combinada com tratamento de conflito.

### 3.5 Jobs agendados

Padrão observado: jobs usam `@Scheduled`. Um job pode ser `synchronized` e processar itens em threads virtuais.

`synchronized` coordena execuções dentro da mesma JVM e não coordena instâncias diferentes.

Padrão recomendado: quando o job puder rodar em mais de uma instância e a execução duplicada causar efeito indevido, avalie a coordenação entre instâncias com o mecanismo que o projeto adotar. Não adicione biblioteca de bloqueio distribuído sem necessidade comprovada e sem verificar compatibilidade com o projeto.

## 4. Integrações externas

### 4.1 Chamadas externas dentro de transações

Padrão observado:

- métodos transacionais que chamam webhook de notificação;
- criação de usuário em provedor de identidade junto com gravação local;
- criação de cliente no provedor de identidade e execução de etapas iniciais de acesso dentro de método transacional.

Falha ou lentidão da integração externa fica acoplada à duração da transação de banco.

Padrão recomendado: mantenha chamadas a sistemas externos fora da transação de banco quando a operação permitir separar os efeitos. Quando a operação existente combinar os dois efeitos dentro da transação, preserve esse comportamento ao alterá-la, salvo se a solicitação incluir a mudança.

### 4.2 Compensação de efeito externo

Padrão observado:

- criação de usuário no provedor de identidade, com tentativa de remoção quando ocorre falha posterior;
- criação de cliente no provedor de identidade, gravação e etapas iniciais dentro de `try`, e remoção do cliente no `catch`, antes de relançar a exceção.

```java
var clientId = acessoService.provisionClient(register.nome(), register.documento());

try {
    var cadastro = repository.save(register, clientId);
    acessoService.completeBootstrap(
            cadastro.id(), clientId, register.nomeResponsavel(), register.emailResponsavel());
    // publicação do evento de cadastro registrado
    return cadastro;
} catch (Exception ex) {
    acessoService.discardClient(clientId);
    throw ex;
}
```

Padrão recomendado: quando uma operação grava no banco e altera um sistema externo, implemente o tratamento de falha de cada efeito e cubra esse tratamento com teste. A reversão do efeito externo depende do sucesso da chamada de compensação. O rollback da transação de banco desfaz as gravações locais e deixa o efeito externo sujeito a essa compensação.

### 4.3 Efeitos colaterais não reversíveis

Envio de e-mail ou notificação, chamada a webhook, gravação de arquivo e alteração em sistema externo podem não ser desfeitos pelo rollback da transação.

Padrão recomendado:

- execute efeitos não reversíveis depois da confirmação da transação quando o resultado depender da gravação local, por exemplo por evento processado após o commit;
- quando o efeito precisar ocorrer antes, defina como registrar ou compensar a falha posterior;
- registre falhas de efeitos complementares para permitir nova tentativa quando o projeto adotar esse comportamento.

### 4.4 Falhas de notificação

Padrão observado: o service captura falhas de envio por WebSocket e de enfileiramento de notificação, registra aviso e mantém a operação principal.

Padrão recomendado: quando a integração for complementar à operação principal, siga o tratamento adotado pelo fluxo equivalente, registrando a falha. Quando a integração fizer parte do resultado da operação, propague a falha conforme o contrato de erros.

### 4.5 Recuperação após falha parcial

Quando uma operação envolve várias gravações, arquivos ou sistemas externos, uma falha intermediária pode deixar parte dos efeitos concluída.

Padrão recomendado:

- reúna em uma transação as gravações no banco que precisam ser confirmadas juntas;
- para efeitos externos, defina compensação, nova tentativa ou registro de pendência, conforme a importância do efeito;
- torne operações que possam ser repetidas seguras para reexecução quando houver nova tentativa;
- registre o estado da operação quando a recuperação depender de processamento posterior.

Use a estratégia mais simples que preserve a consistência exigida pela regra. Fluxos com estados persistidos e reprocessamento só se justificam quando a falha parcial tiver impacto relevante e não puder ser resolvida por transação ou compensação direta.

### 4.6 Eventos entre módulos

Padrão observado: serviços publicam eventos por uma port de publicação dentro de métodos transacionais. Consumidores usam `@ApplicationModuleListener`. A tabela de publicação de eventos pode ser criada por migration.

A configuração pode republicar eventos pendentes ao reiniciar a aplicação, com `republish-outstanding-events-on-restart: true`.

Padrão recomendado: publique eventos pelo mecanismo adotado pelo projeto e mantenha os consumidores preparados para reprocessamento quando a configuração republicar eventos pendentes.

### 4.7 Integração entre aplicações

Padrão observado: um módulo de processamento pode chamar a API de negócio por OpenFeign, obtendo token do provedor de identidade.

Em monólitos modulares, a comunicação interna entre contextos pode usar interfaces de aplicação e eventos, enquanto clientes HTTP ficam restritos a integrações externas.

Padrão recomendado: use a forma de comunicação interna já adotada pelo projeto.

## 5. Testes relacionados

Padrão recomendado: cubra com testes os caminhos de falha das operações que combinam transação, compensação ou integração externa.

Testes unitários podem simular o serviço de integração externa e a publicação de eventos. Listeners e jobs também podem ter testes próprios.

A persistência de compensações executadas dentro de uma transação depende do comportamento transacional em execução. Um teste unitário com mocks verifica as chamadas de compensação. A confirmação de que a compensação foi gravada exige um teste que exercite a transação.
