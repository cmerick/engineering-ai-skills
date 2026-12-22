---
name: spring-security-keycloak
description: Orienta a configuração, a implementação, a manutenção e os testes de autenticação e autorização com Spring Security e Keycloak. Utilize ao configurar uma API como resource server OAuth2 com JWT, validar emissor e audiência do token, converter papéis do Keycloak em autoridades, declarar autorização de endpoints com segurança de método, verificar vínculo do usuário com o recurso, definir endpoints públicos, ajustar CORS e CSRF, configurar clientes e papéis no Keycloak, integrar clientes ao provedor de identidade ou testar regras de acesso.
---

# Spring Security e Keycloak

## Objetivo

Implementar e manter a autenticação e a autorização de aplicações com Spring Security e Keycloak, de forma consistente com a configuração de segurança, as autoridades e as convenções do projeto em que a alteração ocorre.

A Skill [Java e Spring Boot](../java-springboot/SKILL.md) trata da implementação das funcionalidades do backend e indica o que cada endpoint precisa verificar em relação à segurança. Esta Skill detalha a configuração da autenticação, a integração com o Keycloak, a conversão dos tokens em autoridades e as regras de autorização.

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Configuração de uma API como resource server OAuth2 que valida JWT emitidos pelo Keycloak.
- Validação do emissor, da assinatura, da validade e da audiência dos tokens.
- Conversão de papéis e escopos do token em autoridades do Spring Security.
- Declaração de autorização em endpoints com `@PreAuthorize`, `@PostAuthorize` ou regras da cadeia de filtros.
- Verificação do vínculo entre o usuário autenticado e o recurso acessado.
- Definição de endpoints acessíveis sem autenticação.
- Configuração de CORS, CSRF, sessão e respostas de falha de autenticação e de autorização.
- Autenticação de integrações por outros mecanismos usados pela aplicação, como credenciais de cliente, token interno ou certificado.
- Configuração de realm, clientes, papéis, escopos e mapeadores no Keycloak, quando essa configuração fizer parte da tarefa.
- Integração de aplicações cliente, web ou mobile, com o Keycloak.
- Testes de autenticação, autorização e vínculo com o recurso.

## Pré-requisitos e contexto

Antes de implementar:

1. Identifique as versões de Java, Spring Boot e Spring Security no build da aplicação alterada. A API de configuração do Spring Security difere entre versões.
2. Identifique o mecanismo de autenticação usado pela aplicação: JWT do Keycloak como resource server, credenciais de cliente, JWT interno, certificado ou outro.
3. Localize a configuração de segurança, incluindo a cadeia de filtros `SecurityFilterChain`, as regras por caminho, a política de sessão, CORS, CSRF e a habilitação da segurança de método.
4. Identifique como o token é validado, por exemplo pelas propriedades `spring.security.oauth2.resourceserver.jwt.issuer-uri`, `jwk-set-uri` e `audiences`, ou por um `JwtDecoder` configurado em código.
5. Identifique como os papéis do token são convertidos em autoridades e quais prefixos as autoridades usam.
6. Localize endpoints semelhantes e observe as expressões de autorização, as autoridades de leitura e escrita e a verificação de vínculo com o recurso.
7. Identifique o realm, os clientes e os papéis do Keycloak usados pela aplicação, a partir da configuração do projeto.
8. Identifique os testes de segurança existentes e as dependências de teste disponíveis, como `spring-security-test`.

Preserve o mecanismo de autenticação e as convenções de autorização da aplicação alterada. Alterar o provedor de identidade, a forma de autenticação ou o conjunto de autoridades aceito por operações existentes afeta os consumidores e depende de decisão explícita.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md).

Quando as orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. A solicitação explícita do usuário para a tarefa atual.
3. As regras e convenções existentes no repositório e na aplicação alterada.
4. As diretrizes desta Skill.
5. As recomendações gerais de engenharia de software.

Quando uma regra documentada divergir do código, registre a divergência e considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra.

Se o conflito envolver exposição de credenciais, ausência de autorização em uma operação que exige permissão, ampliação de acesso, quebra de contrato ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

## Classificação das orientações

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada em implementações existentes. Orienta a consistência com a aplicação em que aparece. |
| Obrigatório | Deve ser cumprido no escopo desta Skill, respeitada a precedência das orientações. |
| Padrão recomendado | Prática adequada para o contexto descrito. Pode ser ajustada à convenção do projeto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável. A escolha depende do contexto. |
| Abordagem a evitar | Implementação com limitação, risco ou desvantagem relevante. |

## Mecanismos de autenticação

Padrões observados:

| Mecanismo | Características |
| --- | --- |
| Resource server OAuth2 com JWT do Keycloak | A API valida o token emitido pelo Keycloak, usa sessão sem estado e pode habilitar a segurança de método. |
| Credenciais de cliente | Clientes de integração são autenticados por usuário e senha enviados em cabeçalhos. |
| JWT interno | A aplicação valida um token emitido por mecanismo próprio. |
| Certificado | O cliente é identificado por certificado, que pode ser encaminhado por um proxy. |
| Regras de acesso do cliente | O acesso depende de condições do cliente de integração, como estar ativo, origem permitida e operação permitida. |

Obrigatório: siga o mecanismo de autenticação da aplicação alterada. Uma aplicação pode combinar mecanismos para tipos diferentes de cliente; nesse caso, aplique a cada operação o mecanismo previsto para o cliente que a utiliza.

Alternativa a reconhecer em aplicações legadas: integrações antigas com Keycloak podem usar adaptadores próprios do Keycloak para Spring. Esses adaptadores foram descontinuados pelo projeto Keycloak, e a integração atual recomendada para APIs Spring é o resource server OAuth2 do Spring Security. Ao manter uma aplicação que usa o adaptador, preserve o comportamento existente. A migração para o resource server depende de decisão explícita.

## Validação do token

O resource server valida a assinatura do JWT com as chaves públicas do emissor e verifica as claims de validade temporal.

Padrões recomendados:

- Configure o emissor com `issuer-uri`, para que a claim `iss` seja validada contra o emissor esperado. O endereço do emissor de um realm do Keycloak tem a forma `https://<servidor>/realms/<realm>`.
- Quando a aplicação usa `jwk-set-uri` para obter as chaves sem consultar a configuração do emissor na inicialização, mantenha também `issuer-uri`, para preservar a validação de `iss`.
- Valide a audiência com a propriedade `audiences` ou com um validador de `aud`, quando o projeto define qual audiência a API aceita. A audiência indica a quem o token se destina. No Keycloak, a inclusão de audiências no token de acesso depende dos mapeadores de audiência configurados no cliente.
- Obtenha o endereço do emissor e a audiência da configuração de ambiente do projeto.
- Preserve os validadores personalizados existentes, como tolerância de diferença de relógio, ao acrescentar validações.

Abordagens a evitar:

- aceitar tokens sem validar a assinatura;
- remover a validação do emissor para contornar falhas de configuração;
- desabilitar a verificação de validade do token.

## Conversão de papéis em autoridades

Por padrão, o Spring Security converte os escopos das claims `scope` ou `scp` em autoridades com o prefixo `SCOPE_`.

No Keycloak, por padrão, os papéis de realm são incluídos no token de acesso na claim `realm_access`, e os papéis de cliente na claim `resource_access`, separados pelo identificador de cada cliente.

Padrão recomendado: use o conversor de autoridades já definido pela aplicação, que extrai os papéis das claims usadas pelo projeto. As expressões de autorização dependem dos nomes e prefixos produzidos por esse conversor. Ao alterar o conversor, verifique todas as expressões que usam as autoridades afetadas.

Quando a aplicação combina escopos e papéis, o conversor pode reunir autoridades de mais de uma claim. Siga a combinação existente.

Obrigatório: as expressões de autorização devem usar os nomes de autoridade exatamente como o conversor da aplicação os produz, incluindo prefixos como `ROLE_` quando existirem. `hasRole('ADMIN')` verifica a autoridade `ROLE_ADMIN`, enquanto `hasAuthority('ADMIN')` verifica `ADMIN`.

## Autorização de endpoints

Padrão observado: autorização declarativa com `@PreAuthorize`, com autoridades de leitura e escrita separadas por recurso, como `cadastro-read` e `cadastro-write`. As expressões podem aceitar também autoridades administrativas.

A segurança de método com `@PreAuthorize` e `@PostAuthorize` precisa estar habilitada na configuração, por exemplo com `@EnableMethodSecurity`.

Obrigatório:

- Declare a autorização de cada operação protegida no backend. Endpoints sem declaração específica ficam sujeitos apenas à regra geral da cadeia de segurança, que costuma exigir somente autenticação.
- Aplique a autorização também às operações de upload, download e exclusão de anexos do recurso.
- Exija, para operações que alteram dados ou revelam credenciais, a autoridade correspondente à escrita ou à administração dessa credencial.
- A restrição de rotas no frontend controla a navegação e não substitui a autorização no backend.

Padrões recomendados:

- Reutilize as constantes e expressões de autorização definidas pelo recurso.
- Mantenha a separação entre autoridades de leitura e de escrita adotada pelo recurso.
- Ao definir regras por caminho na cadeia de filtros, declare as regras mais específicas antes das mais gerais, porque a primeira regra correspondente é aplicada.
- Verifique se a anotação de autorização está em um método chamado por meio do proxy do Spring. Chamadas internas dentro da mesma classe não passam pelo proxy e não executam a verificação de segurança de método.

Abordagens a evitar:

- rotas internas que exigem somente autenticação quando a operação depende de autoridade específica;
- consulta ou regeneração de credencial de integração autorizada por expressão que aceita autoridades de leitura, quando a consulta devolve segredo;
- autorização aplicada somente a parte das operações de um recurso, sem justificativa no requisito.

## Vínculo com o recurso

Padrão observado: o controller combina autoridades com a verificação de vínculo do usuário autenticado com o recurso, por meio de um componente chamado na expressão de autorização. A consulta por identificador pode usar `@PostAuthorize` para verificar o vínculo do recurso retornado.

DTOs podem implementar uma interface compartilhada que identifica o titular do recurso, usada pelas expressões de autorização.

Obrigatório:

- Quando uma operação acessa um recurso pertencente a um titular, aplique a verificação de vínculo usada pelas demais operações desse recurso.
- Determine o escopo de acesso no servidor a partir do usuário autenticado ou de uma verificação de vínculo.
- Obtenha a autoria de uma operação a partir do usuário autenticado quando essa autoria representar quem executou a ação.

Abordagens a evitar:

- operação de alteração que aceita autoridade administrativa e não aplica a verificação de vínculo presente nas demais operações do mesmo recurso;
- escopo por titular definido apenas pelo filtro enviado pelo cliente;
- autoria recebida no corpo da requisição.

Padrão recomendado: em listagens, aplique o filtro pelo titular na consulta ao banco, a partir do usuário autenticado, para que registros de outros titulares não sejam carregados nem devolvidos.

## Endpoints públicos e monitoramento

Endpoints liberados na configuração de segurança, por exemplo com `permitAll`, ficam acessíveis sem autenticação.

Obrigatório:

- Libere um endpoint sem autenticação somente quando esse acesso fizer parte do requisito, e limite a resposta aos dados necessários.
- Não libere endpoints de monitoramento ou de administração antes da regra que exige a permissão correspondente.

Abordagens a evitar:

- endpoints públicos que devolvem dados cadastrais, incluindo documentos pessoais;
- canal de comunicação em tempo real liberado sem autenticação;
- API sem autenticação acessível fora do ambiente previsto;
- liberação ampla de caminhos com curingas que inclua operações protegidas.

## Sessão, CSRF e CORS

Padrão observado: APIs resource server com sessão sem estado.

Padrões recomendados:

- Preserve a política de criação de sessão configurada pela aplicação.
- Preserve a configuração de proteção contra CSRF da aplicação. A proteção contra CSRF é relevante quando o navegador envia credenciais automaticamente, como cookies de sessão. Em APIs que recebem o token somente no cabeçalho `Authorization`, a aplicação pode ter essa proteção desabilitada. Não desabilite a proteção em aplicações que autenticam por cookie sem confirmar o impacto.
- Restrinja as origens permitidas no CORS às origens das aplicações cliente previstas pelo projeto.
- Não permita credenciais no CORS em conjunto com qualquer origem.

## Respostas de falha

Padrões recomendados:

- Requisição sem autenticação válida, como token ausente, expirado ou inválido, responde com o status de não autenticado, normalmente 401, conforme o tratamento configurado.
- Requisição autenticada sem a permissão exigida responde com acesso negado, normalmente 403. O tratamento centralizado pode converter `AccessDeniedException` nesse status.
- Preserve o corpo de erro definido pelo projeto para essas respostas.
- Não inclua na resposta detalhes do token, da validação ou da configuração de segurança. Registre esses detalhes no log quando forem necessários para diagnóstico, sem registrar o token completo.

## Outros mecanismos de autenticação

Padrões recomendados para aplicações que autenticam integrações por credenciais de cliente, token interno ou certificado:

- Compare segredos com o mecanismo de comparação adotado pelo projeto e armazene senhas com o mecanismo de hash adotado.
- Verifique se o cliente está ativo e se tem permissão para a operação solicitada, quando as regras de acesso do cliente incluem essas condições.
- Aceite certificado recebido por cabeçalho somente quando houver garantia de que o proxy controla esse cabeçalho e remove valores enviados pelo cliente.

Abordagem a evitar: compatibilidade de senha que compara valores sem proteção adequada.

## Credenciais e segredos

Obrigatório:

- Mantenha credenciais, segredos de clientes e chaves fora dos arquivos versionados. Use variáveis de ambiente ou o mecanismo de segredos adotado pelo ambiente.
- Não inclua credenciais ou segredos em respostas que não precisam desses valores.
- Não registre tokens, senhas ou segredos em logs.
- Não inclua senha temporária no conteúdo persistido de notificações.

Clientes confidenciais do Keycloak possuem segredo, que deve permanecer somente no servidor que o utiliza. Aplicações executadas no navegador ou em dispositivos móveis são clientes públicos e não devem conter segredo de cliente.

## Configuração do Keycloak

Quando a tarefa envolver a configuração do Keycloak:

Padrões recomendados:

- Preserve o realm e os clientes usados pela aplicação, incluindo os identificadores de cliente exigidos por compatibilidade.
- Crie papéis e autoridades com a nomenclatura adotada pelo projeto, como autoridades de leitura e escrita por recurso.
- Configure URIs de redirecionamento e origens web dos clientes com os endereços específicos das aplicações. Evite curingas amplos.
- Em clientes públicos que usam fluxo baseado em redirecionamento, use o fluxo de código de autorização com PKCE, seguindo a biblioteca de autenticação adotada pelo projeto.
- Inclua no token somente as claims necessárias às aplicações, por meio dos escopos e mapeadores do cliente.
- Registre alterações de configuração do realm na forma versionada adotada pelo projeto, como arquivos de exportação, quando existir.

Obrigatório:

- Não altere a configuração de um servidor Keycloak compartilhado ou de ambiente remoto sem autorização.
- Não altere papéis, clientes ou mapeadores usados por aplicações existentes sem verificar os consumidores afetados.

## Clientes do provedor de identidade

Padrões observados: autenticação no navegador com cliente do provedor de identidade e proteção de rotas no frontend por papéis.

Padrões recomendados:

- Use a biblioteca de autenticação adotada pelo cliente e preserve o fluxo configurado.
- Um componente de rota privada deve concluir a verificação de autenticação e de permissão antes de renderizar o conteúdo protegido.
- Em aplicações mobile, armazene tokens somente em armazenamento seguro, conforme a Skill [React Native e Expo](../../frontend/react-native-expo/SKILL.md).
- Ao encerrar a sessão, remova os tokens e os dados do usuário mantidos pelo cliente.

## Testes

Padrões recomendados:

- Crie ou atualize testes para as regras de autenticação e autorização alteradas, seguindo o tipo de teste usado no módulo.
- Teste o conversor de autoridades com tokens que contenham as claims usadas pelo projeto.
- Teste a verificação de vínculo com usuários vinculados e não vinculados ao recurso.
- Quando o comportamento depender da cadeia de filtros, da validação do token ou da segurança de método, avalie um teste de integração com as dependências de teste já disponíveis, como `spring-security-test`.
- Cubra requisição sem token, token inválido, usuário autenticado sem a autoridade exigida, usuário com a autoridade exigida e acesso a recurso de outro titular, quando aplicáveis.

Testes unitários de controller que chamam o método diretamente não executam a segurança de método. Para verificar a autorização declarada, use um teste que passe pelo mecanismo de segurança.

A estratégia geral de testes pertence à Skill [Testes](../../engineering/testing/SKILL.md).

## Diretrizes

### Obrigatórias

- Siga o mecanismo de autenticação, a configuração de segurança e as convenções de autorização da aplicação alterada.
- Mantenha a validação da assinatura, do emissor e da validade dos tokens.
- Declare a autorização de cada operação protegida no backend, incluindo operações de anexos.
- Aplique a verificação de vínculo com o titular nas operações que acessam recursos de um titular.
- Libere endpoints sem autenticação somente quando o requisito exigir esse acesso.
- Mantenha credenciais e segredos fora dos arquivos versionados, das respostas e dos logs.
- Não altere a configuração de servidores Keycloak compartilhados ou remotos sem autorização.
- Crie ou atualize testes para as regras de acesso alteradas.
- Execute os testes e o build aplicáveis, e informe o que não foi executado e o motivo.

### Recomendações

- Valide a audiência do token quando o projeto define a audiência aceita pela API.
- Use nomes de autoridades coerentes com o conversor e com a nomenclatura do projeto.
- Aplique o princípio do menor privilégio: conceda a cada operação somente as autoridades necessárias.
- Revise regras por caminho com curingas para confirmar quais operações elas abrangem.

## Procedimento

1. Faça a inspeção inicial e identifique o mecanismo de autenticação, a configuração de segurança e o conversor de autoridades.
2. Aplique a precedência das orientações quando houver divergência.
3. Confirme quais clientes usam a operação e quais permissões e vínculos ela exige.
4. Implemente a autenticação e a autorização seguindo as convenções da aplicação.
5. Verifique endpoints públicos, regras por caminho, CORS e CSRF afetados pela alteração.
6. Quando a tarefa envolver o Keycloak, ajuste clientes, papéis e mapeadores conforme as convenções do projeto e a autorização recebida.
7. Verifique que nenhum segredo foi incluído em arquivos versionados, respostas ou logs.
8. Crie ou atualize os testes das regras de acesso.
9. Execute os testes e o build.
10. Informe o que foi alterado, as validações executadas e as pendências.

## Exemplos

Exemplo fictício de configuração do resource server por propriedades, com validação de emissor e audiência:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${IDENTIDADE_ISSUER_URI}
          audiences: api-exemplo
```

Os valores vêm da configuração de ambiente. A audiência `api-exemplo` é fictícia; use a audiência definida pelo projeto.

Exemplo fictício de autorização por autoridade e por vínculo com o recurso:

```java
@GetMapping("/{id}")
@PreAuthorize("hasAnyAuthority('cadastro-read') and @vinculoCadastro.pertenceAoUsuario(#id)")
public ResponseEntity<CadastroResponse> buscar(@PathVariable UUID id) {
    return ResponseEntity.ok(cadastroService.buscar(id));
}

@PutMapping("/{id}")
@PreAuthorize("hasAnyAuthority('cadastro-write') and @vinculoCadastro.pertenceAoUsuario(#id)")
public ResponseEntity<Void> atualizar(@PathVariable UUID id, @Valid @RequestBody CadastroRequest request) {
    cadastroService.atualizar(id, request);
    return ResponseEntity.noContent().build();
}
```

`vinculoCadastro` representa o componente de verificação de vínculo adotado pelo projeto. Use os nomes de autoridades e o componente existentes na aplicação.

Exemplo fictício da estrutura das claims de papéis em um token do Keycloak, com a configuração padrão:

```json
{
  "realm_access": {
    "roles": ["cadastro-read"]
  },
  "resource_access": {
    "api-exemplo": {
      "roles": ["cadastro-write"]
    }
  }
}
```

O conversor da aplicação define quais dessas claims se tornam autoridades e com qual prefixo.

## Validação

- O build e os testes do módulo concluem com o comando definido no projeto.
- Requisições sem token ou com token inválido, expirado ou emitido por outro emissor são rejeitadas como não autenticadas.
- Tokens destinados a outra audiência são rejeitados quando o projeto valida a audiência.
- Usuário autenticado sem a autoridade exigida recebe acesso negado na operação protegida.
- Usuário sem vínculo com o recurso não acessa nem altera o recurso de outro titular.
- Os endpoints públicos correspondem somente aos acessos previstos pelo requisito.
- As operações de anexos aplicam a autorização do recurso.
- Nenhum segredo ou token foi incluído em arquivos versionados, respostas ou logs.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Implementação de funcionalidades em backend Java com Spring Boot | [java-springboot](../java-springboot/SKILL.md) |
| Autorização em backend Node.js com TypeScript | [nodejs-typescript](../nodejs-typescript/SKILL.md) |
| Proteção de rotas no frontend web | [react-typescript](../../frontend/react-typescript/SKILL.md) |
| Autenticação e armazenamento de tokens em aplicações mobile | [react-native-expo](../../frontend/react-native-expo/SKILL.md) |
| Desenho de contratos de APIs REST, incluindo respostas de erro | [rest-api-design](../rest-api-design/SKILL.md) |
| Estratégia geral de testes | [testing](../../engineering/testing/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Spring Security: resource server OAuth2 com JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
- [Spring Security: segurança de método](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [Spring Security: proteção contra CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
- [Spring Security: CORS](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html)
- [Keycloak: endpoints OpenID Connect](https://www.keycloak.org/securing-apps/oidc-layers)
- [Keycloak: guia de administração do servidor](https://www.keycloak.org/docs/latest/server_admin/)
- [Keycloak: descontinuação dos adaptadores](https://www.keycloak.org/2022/02/adapter-deprecation)
- [Java e Spring Boot](../java-springboot/SKILL.md)
- [Validação, exceções e segurança no Java e Spring Boot](../java-springboot/references/validacao-excecoes-e-seguranca.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
