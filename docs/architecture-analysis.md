# Análise de abordagens arquiteturais

Este documento reúne, de forma generalizada, conhecimentos técnicos de arquitetura e implementação obtidos durante a preparação da biblioteca. Os achados são apresentados por abordagem e por tema técnico.

As descrições distinguem padrão observado, padrão recomendado, alternativa válida e abordagem a evitar. Um padrão observado descreve uma forma existente de implementação e não se torna obrigatório para outros projetos.

Este documento segue a [política de confidencialidade, anonimização e proteção das fontes](../.agents/skills/comum/confidencialidade.md). Os exemplos usam nomes genéricos.

## 1. Critérios de classificação

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com o módulo em que aparece. |
| Padrão recomendado | Abordagem considerada adequada para o contexto descrito. |
| Alternativa válida | Outra abordagem tecnicamente aceitável, cuja escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## 2. Formas de organização

### 2.1 Camadas técnicas

Padrão observado: o fluxo segue controller, service, repository e banco de dados. Os pacotes são separados por responsabilidade técnica, como `controller`, `service`, `persistence`, `models/dtos` e `models/mappers`. Os services são classes concretas anotadas com `@Service`.

Uma aplicação pode separar a API de negócio, um processamento agendado e uma biblioteca compartilhada. O processamento pode consumir a API por cliente HTTP, sem acessar o banco diretamente. A biblioteca pode compartilhar segurança, exceções e configuração de integração.

Vantagens:

- o caminho de uma operação é previsível e uniforme entre recursos;
- a persistência e as regras podem ficar concentradas em um único serviço;
- o processamento assíncrono pode permanecer separado do ciclo de requisições da API.

Limitações:

- services de fluxos complexos podem acumular orquestração, integrações externas e montagem de mensagens;
- um processamento separado depende da disponibilidade da API e pode duplicar DTOs e enums;
- contratos duplicados entre módulos exigem atualização coordenada.

Uso: módulos que já organizam o código por camada técnica e usam services concretos.

### 2.2 Camadas com facade

Padrão observado: o fluxo segue controller, facade, service e repository. A facade pode executar a validação de entrada e chamar o service.

Em uma mesma aplicação, parte dos controllers pode usar facade, enquanto outros chamam o service diretamente. Services podem trabalhar com entidades JPA e DTOs, e alguns controllers podem converter a resposta.

Vantagem: a validação de entrada fica concentrada antes do service nos fluxos que passam pela facade.

Limitação: fluxos que ignoram a facade deixam essa etapa fora do ponto comum. A separação entre modelo de persistência e contrato externo depende do mapeamento de cada fluxo.

Uso: recursos que já passam pela facade. Em recursos que chamam o service diretamente, mantenha o fluxo existente e o ponto em que a validação ocorre.

### 2.3 Organização hexagonal por subdomínio

Padrão observado:

```text
api/controller → app/*Service → app/impl/*ServiceImpl → app/port/*Port → infra/*Adapter
```

- O controller depende da interface de serviço e de um mapper de DTO.
- O serviço de aplicação depende de ports para persistência e integrações.
- O adapter implementa a port e acessa o repositório de persistência ou outro mecanismo.
- O domínio pode usar records e expor métodos de regra ou de enriquecimento imutável, como `withXxx`.

Vantagens:

- a persistência e as integrações ficam atrás de interfaces;
- o domínio permanece separado das entidades de persistência e dos DTOs HTTP;
- a estrutura se repete de forma previsível entre subdomínios.

Abordagens a evitar nesse modelo:

- serviço de aplicação que importa ou devolve DTO HTTP;
- serviço de aplicação que depende de classe de infraestrutura;
- serviço de aplicação que recebe tipos específicos de upload HTTP;
- serviço de aplicação que usa diretamente entidade e repositório JPA;
- serviço de aplicação que injeta implementação concreta quando existe interface;
- serviço de aplicação que recebe objetos da requisição HTTP.

Uso: módulos que já adotam essa separação. Introduzir essa estrutura em um módulo organizado por camadas é uma mudança arquitetural e depende de decisão explícita.

### 2.4 Monólito modular

Padrão observado: os contextos de negócio são separados em módulos de build e reunidos em um único deploy por um módulo de composição.

Com Spring Modulith, cada módulo pode declarar dependências permitidas com `@ApplicationModule`. Pacotes destinados a outros módulos podem receber `@NamedInterface`. Um teste de aplicação pode verificar a estrutura com `ApplicationModules.of(Application.class).verify()`.

Contratos de eventos usados por outros módulos podem ficar em módulos próprios. A auditoria pode consumir esses eventos sem depender da implementação dos produtores.

A comunicação síncrona entre contextos pode usar interfaces de aplicação. Clientes HTTP podem ficar restritos a integrações externas, como provedor de identidade e serviços de terceiros.

O banco pode usar um schema por contexto. Referências entre contextos podem ser armazenadas como identificadores, sem associação direta entre entidades.

Vantagens:

- os limites entre módulos ficam declarados e podem ser verificados por teste;
- a auditoria fica desacoplada dos produtores por eventos;
- os contextos compartilham um único processo de implantação.

Pontos de revisão:

- dependência permitida de um pacote de infraestrutura de outro módulo;
- interface nomeada que expõe mais tipos do que os consumidores precisam;
- documentação interna desatualizada em relação aos módulos existentes.

### 2.5 Processamento em lote

Padrão observado: o código é organizado por job, e cada job separa etapas como configuração, auditoria, leitura, deduplicação, divisão, carga, troca de tabelas, índice e finalização.

Uma configuração com Spring Batch pode encadear essas etapas e ser ativada por propriedade de configuração. Módulos desse tipo podem não expor controllers REST.

Vantagem: cada etapa possui responsabilidade delimitada e pode ter testes próprios.

Uso: alterações em jobs que já seguem essa separação.

### 2.6 Aplicação legada com controller concentrado

Padrão observado: um controller concentra várias operações e injeta diversos serviços por campo. Uma classe-base pode preencher um envelope de resposta com identificador, código e mensagem e converter exceções em códigos de retorno.

Essas aplicações podem usar versões antigas da plataforma e de suas APIs.

Uso: manutenção do legado, preservando estrutura, versões e contrato existente. Uma aplicação nova que substitui o legado pode distribuir cada operação em estrutura própria e manter compatibilidade com o contrato anterior.

### 2.7 Controller e service

Padrão observado em aplicações pequenas ou conectores: o controller expõe poucos endpoints e delega a um service, sem camadas adicionais.

Uso: alterações nessas aplicações, seguindo a divisão existente e as versões utilizadas.

### 2.8 Módulos funcionais em Node.js

Padrão observado: uma API Express em TypeScript organiza cada recurso em um módulo que reúne rotas, validação, controller, service e repository. O frontend React pode organizar páginas e componentes por funcionalidade, com código compartilhado separado.

Fluxo recorrente:

```text
Rota → validação → controller → service → repository → ORM → banco de dados
```

Os módulos podem ser objetos exportados, com dependências importadas diretamente.

Vantagem: os arquivos de uma funcionalidade ficam reunidos e o fluxo da requisição é previsível.

Abordagens a evitar:

- acesso direto ao mecanismo de persistência em services quando o módulo usa repositories;
- operações de arquivo e infraestrutura executadas no controller;
- validação manual no controller quando existe schema definido para a mesma entrada;
- respostas que devolvem registros de persistência com relacionamentos internos, pois mudanças no carregamento alteram o contrato HTTP.

## 3. Várias aplicações no mesmo repositório

Padrão observado: um repositório pode reunir aplicações em estágios diferentes, como API modular, aplicação de gestão em camadas, processamento em lote, aplicação legada, jobs e conector. Essas aplicações podem compartilhar bancos.

Cada aplicação pode ter convenções próprias. Uma convenção de uma aplicação não deve ser tratada automaticamente como convenção das demais.

Versões de linguagem, framework e bibliotecas podem diferir entre aplicações do mesmo repositório. Identifique as versões do módulo alterado antes de implementar.

## 4. Controllers e contratos HTTP

Padrões observados:

- controllers REST com injeção por construtor;
- retorno por objeto de resposta HTTP;
- identificador no caminho;
- filtros de listagem vinculados aos parâmetros da consulta;
- autorização declarativa nos endpoints que exigem permissão.

Convenção observada em cadastros:

| Operação | Método e caminho | Status |
| --- | --- | --- |
| Listar | `GET` na raiz do recurso | 200 |
| Consultar por identificador | `GET {id}` | 200 |
| Criar | `POST` na raiz | 201 |
| Atualizar | `PUT {id}` | 204 |
| Ativar | `PUT {id}/ativar` | 202 |
| Inativar logicamente | `DELETE {id}/inativar` | 202 |

Alternativas válidas por compatibilidade com consumidores anteriores:

- caminhos de listagem e consulta por parâmetro, com criação e atualização respondendo 200;
- consulta identificada por código no caminho, com envelope de identificador, código e mensagem;
- falhas de negócio representadas por código no corpo, com HTTP 200;
- prefixo de versão da API aplicado por configuração.

Padrão recomendado: preserve o contrato HTTP público existente, incluindo caminhos, parâmetros, status e formato de resposta, salvo quando a alteração do contrato fizer parte da solicitação.

O local de conversão da resposta pode variar. O service pode devolver a entidade e o controller convertê-la, ou o service pode devolver o DTO. Ao estender um recurso, mantenha o local usado por ele.

## 5. DTOs e mapeamento

Alternativas observadas:

| Abordagem | Características |
| --- | --- |
| Classes com Lombok | DTOs mutáveis, separados por operação, com sufixos como `Request`, `Update`, `SearchRequest`, `Response` ou `DTO` |
| Records | Objetos imutáveis usados em respostas ou em entradas de domínio |
| ModelMapper | Conversão automática baseada em correspondência de nomes, que pode usar estratégia estrita |
| MapStruct entre entidade e DTO | Conversão declarativa entre persistência e contrato HTTP |
| MapStruct separado | Um mapper entre entidade e domínio e outro entre domínio e DTO HTTP |
| Mapeamento manual | Cópia explícita de campos, adequada quando a resposta inclui dados que não pertencem à origem |
| Schemas de validação | Em TypeScript, contratos de entrada definidos por schema, com tipos inferidos |
| Projeção de resposta | Remoção de campos internos antes de devolver o registro |

Padrão recomendado: siga os nomes, o formato e a forma de mapeamento do módulo.

Abordagens a evitar:

- resposta em mapa sem estrutura declarada, salvo exigência de compatibilidade;
- exposição de propriedades internas que outras respostas do mesmo recurso removem;
- credencial ou segredo incluído em resposta de consulta;
- contratos equivalentes declarados em mais de um lugar sem necessidade, pois exigem alteração coordenada.

Enriquecimento de listas com uma consulta por item é uma abordagem a evitar, porque o número de consultas cresce com o tamanho da lista. Padrão recomendado: carregar os dados relacionados em consultas agrupadas.

## 6. Persistência

Padrões observados:

- Spring Data JPA com PostgreSQL;
- Specifications para filtros dinâmicos;
- JDBC com parâmetros nomeados para consultas específicas;
- ORM com migrations próprias em aplicações TypeScript;
- tabelas com prefixo convencional;
- identificadores UUID, inteiros ou sequências, conforme a tabela;
- UUID v7 gerado pelo banco;
- relacionamentos representados por colunas de identificador ou por associações explícitas;
- inativação lógica por status;
- várias fontes de dados na mesma aplicação, separadas por finalidade;
- enums persistidos como códigos curtos.

Para atributos de Specifications, o uso do metamodelo gerado é recomendado quando o projeto o gera, pois a compilação verifica o nome do atributo. Referências textuais são uma abordagem a evitar em código novo quando o metamodelo está disponível.

Migrations podem usar Liquibase, com SQL explícito e rollback, um changelog mestre por banco ou migrations por módulo reunidas em um mestre no módulo de composição. Cargas por ambiente podem usar contextos.

Pontos de revisão:

- divergência de obrigatoriedade entre entidade e definição da tabela;
- listagens sem paginação quando o volume pode crescer;
- sessão de persistência aberta durante a resposta;
- identificador de relacionamento sem chave estrangeira;
- configuração de auditoria habilitada sem campos auditados.

## 7. Validação e exceções

Alternativas observadas:

- verificações imperativas no service;
- validação declarada no DTO e executada pela facade;
- validadores próprios na camada de aplicação;
- Bean Validation nos DTOs de entrada;
- schemas de validação aplicados por middleware;
- validação de formulários no frontend.

Padrão recomendado: valide entradas no servidor com o mecanismo já adotado pelo módulo. A validação do frontend reduz entradas inválidas enviadas pelo formulário, mas não substitui a validação no servidor.

Mantenha limites e obrigatoriedade equivalentes no backend e no frontend quando ambos validarem o mesmo campo.

O tratamento de exceções pode ser centralizado, com corpo contendo mensagem e data e erros por campo nas falhas de validação. Conflitos podem responder 409 quando o projeto define essa exceção.

Abordagens a evitar:

- exceções de situações previstas que escapam do contrato de erros e resultam em erro interno;
- mensagem de exceção interna devolvida ao cliente em falha de integração;
- condição de tratamento de erro no cliente que aceita qualquer status por combinação incorreta de comparações;
- violação de restrição única tratada apenas como erro interno quando o conflito é previsível.

## 8. Segurança

Padrões observados:

- API como resource server OAuth2, com JWT de provedor de identidade, sessão sem estado e segurança de método;
- autenticação de clientes por usuário e senha em cabeçalhos, token interno ou certificado;
- autorização por autoridades de leitura e escrita;
- autorização que verifica o vínculo do usuário com o recurso;
- restrição de rotas no frontend por papéis.

Padrão recomendado: aplique autorização no backend em cada operação que exige permissão. A restrição de navegação no frontend não substitui essa verificação.

Quando os dados pertencem a um titular, determine o escopo de acesso no servidor a partir do usuário autenticado ou de uma verificação de vínculo.

Obtenha a autoria de uma operação a partir do usuário autenticado quando ela representar quem executou a ação.

Abordagens a evitar:

- endpoints de anexos ou alterações sem a autorização aplicada às demais operações do recurso;
- escopo por titular definido apenas pelo filtro enviado pelo cliente;
- autoria recebida no corpo da requisição;
- endpoints públicos que devolvem dados cadastrais;
- rotas internas que exigem somente autenticação quando a operação depende de permissão;
- consulta de chave ou segredo de integração autorizada por permissão de leitura;
- canal de comunicação em tempo real liberado sem autenticação;
- certificado recebido por cabeçalho aceito sem garantia de que o proxy controla esse cabeçalho;
- compatibilidade de senha que compara valores sem proteção adequada;
- credenciais em arquivos versionados;
- senha temporária registrada no conteúdo persistido de notificações;
- API sem autenticação acessível fora do ambiente previsto;
- liberação ampla de endpoints de monitoramento antes da regra que exige permissão;
- nomes de arquivos recebidos usados na composição de caminhos sem restrição ao diretório previsto;
- destino de chamada externa definido por dado cadastrado sem restrição de destino.

## 9. Transações, concorrência e integrações

Padrões observados:

- operações de escrita transacionais;
- controle otimista por coluna de versão;
- publicação de eventos consumidos por listeners;
- orquestração de fluxos entre contextos, com compensação em caso de falha;
- jobs agendados no contexto responsável ou em processamento separado;
- chamadas a sistemas externos dentro de operações de escrita.

Padrões recomendados:

- defina a fronteira da transação de acordo com as gravações que precisam permanecer consistentes;
- reúna em uma transação as gravações relacionadas quando uma falha parcial deixaria o estado inconsistente;
- avalie o efeito de chamadas externas dentro de transações sobre a duração e a consistência;
- verifique em qual transação uma compensação será persistida, pois uma exceção pode marcar a transação compartilhada para rollback;
- trate efeitos colaterais que não podem ser desfeitos pelo banco, como envio de mensagens e gravação de arquivos;
- use controle otimista ou pessimista quando houver concorrência relevante;
- garanta unicidade com restrição no banco, além de verificação prévia;
- gere números sequenciais por mecanismo que preserve unicidade sob concorrência;
- coordene jobs entre instâncias quando a execução duplicada causar efeito indevido;
- defina recuperação ou nova tentativa para falhas parciais.

Abordagens a evitar:

- número de negócio calculado por contagem de registros;
- compensação executada dentro da transação que capturou a falha, sem verificar se ela será confirmada;
- várias gravações relacionadas executadas separadamente quando precisam ser atômicas;
- arquivo gravado antes do registro sem remoção quando a gravação do registro falha;
- sincronização limitada a uma instância quando várias instâncias executam o mesmo job;
- timeout que encerra a espera sem cancelar a tarefa executada em segundo plano, quando isso afeta a consistência.

Não aplique soluções complexas sem necessidade comprovada.

## 10. Integração com modelos de IA

Padrão observado: provedores de modelos podem implementar uma interface comum e ser selecionados pelo mesmo fluxo. A inferência pode ocorrer no cliente, e o servidor pode validar o resultado estruturado e calcular indicadores com regras determinísticas.

Vantagem: a pontuação final segue regras próprias, independentes de uma nota atribuída pelo modelo.

Limitações:

- o fluxo pode depender da orquestração feita pelo cliente e ficar em estado intermediário se houver interrupção;
- o servidor valida a estrutura do resultado, mas o conteúdo pode vir do cliente;
- documentação que descreve apenas parte dos provedores pode divergir da implementação.

## 11. Testes

Padrões observados:

- testes unitários com JUnit e Mockito;
- testes de serviços, validadores, adapters, listeners e domínio;
- testes de controller;
- verificação da estrutura de módulos com Spring Modulith;
- testes de integração;
- testes de funções, schemas e cálculos com Vitest;
- medição de cobertura com exclusões configuradas.

Abordagens a evitar como situação a revisar:

- cobertura restrita a poucos testes enquanto regras, contratos, permissões e persistência permanecem sem testes;
- testes desativados;
- regras internas que mencionam tipos de teste ausentes do código.

Padrão recomendado: crie ou atualize testes para o comportamento alterado, seguindo o tipo de teste usado no módulo. Quando o comportamento depender do contexto do framework, da serialização HTTP, da segurança ou do banco, avalie um teste de integração com as dependências já disponíveis.

## 12. Qualidade e manutenção

Ao revisar código, avalie:

- consultas executadas para cada item de uma lista;
- exposição desnecessária de propriedades internas;
- métodos extensos ou com múltiplas responsabilidades;
- duplicação de regras de negócio;
- acoplamento desnecessário;
- abstrações prematuras ou excessivas;
- complexidade desnecessária;
- impacto sobre contratos existentes;
- compatibilidade com versões e dependências;
- concorrência e consistência transacional;
- imports sem uso, código comentado e código sem uso identificado;
- grafias divergentes em nomes estruturais;
- rotas duplicadas para a mesma operação;
- divergências entre documentação e implementação.

Nomes já publicados como pacote, classe usada por outros componentes ou contrato devem permanecer enquanto a correção não fizer parte da solicitação. Em código novo, use a grafia correta e a convenção do módulo.

Considere o contexto existente e evite refatorações sem necessidade relacionada à tarefa ou a um risco relevante.

## 13. Frontend

Padrões observados:

- aplicações React com TypeScript;
- serviços HTTP por recurso;
- modelos de resposta próprios;
- formulários com bibliotecas de formulário e schemas de validação;
- estado remoto com biblioteca de consultas;
- estado de interface com biblioteca de estado global;
- autenticação no navegador com cliente do provedor de identidade;
- proteção de rotas por papéis;
- pacotes compartilhados entre aplicações de frontend;
- organização por funcionalidade.

Ponto de revisão: componente de rota privada que renderiza o conteúdo antes de concluir a verificação de permissão executada depois da renderização.

## 14. Uso deste documento

Use estas abordagens para reconhecer a organização e as convenções de um projeto e para avaliar alternativas. A convenção existente no projeto alterado prevalece sobre uma abordagem observada em outro contexto, respeitada a precedência da política de confidencialidade.

As orientações aplicáveis à implementação em Java e Spring Boot estão na Skill [java-springboot](../.agents/skills/backend/java-springboot/SKILL.md).
