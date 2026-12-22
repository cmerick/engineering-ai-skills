# Validação, exceções e segurança

Referência da Skill [java-springboot](../SKILL.md).

As abordagens de validação descritas na tabela são alternativas válidas. A escolha segue o mecanismo do módulo alterado. Os exemplos usam nomes fictícios.

## 1. Alternativas de validação

| Abordagem | Onde as regras ficam | Onde a validação é executada |
| --- | --- | --- |
| Verificação imperativa | Métodos do service | Service, lançando `BadRequestException` |
| SentinelFlow no DTO | Método `setValidation` do DTO de entrada | Facade |
| SentinelFlow em validador próprio | Classe `*Validator` em `app` | Service, antes das demais operações |
| Bean Validation | Anotações como `@NotBlank` no request | `@Valid` no parâmetro do controller |

Obrigatório: valide no servidor os dados de entrada que possuem regras de obrigatoriedade, formato ou limite. A validação do formulário no frontend não substitui a validação da API.

Use o mecanismo adotado pelo módulo ou pelo recurso alterado.

### SentinelFlow em validador da aplicação

```java
@Component
@RequiredArgsConstructor
public class CadastroRegisterValidator {

    private final ValidatorFactory validator;
    private final ValidationFactory validation;

    public void validate(CadastroRegister register) throws ValidatorException {
        Validate logic = (validator, validations) -> validator.create(register)
                .field("nome", CadastroRegister::nome)
                .add(validations.isNotBlank("campo é obrigatório"))
                .add(validations.lengthMin(2, "deve ter ao menos 2 caracteres"))
                .end()
                .field("documento", CadastroRegister::documento)
                .add(validations.isNotBlank("campo é obrigatório"))
                .add(validations.cnpj("inválido"))
                .end()
                .validate();

        logic.validate(validator, validation);
    }
}
```

O validador atua sobre o record de domínio recebido pela aplicação.

### SentinelFlow no DTO e na facade

```java
public ClienteResponse register(ClienteRegisterRequest requestEntity) throws ValidatorException {
    var v = validator.create(requestEntity);
    requestEntity.setValidation(v, validations);
    v.validate();
    return clienteService.register(requestEntity);
}
```

O método `setValidation` do DTO pode ser marcado com `@JsonIgnore`.

### Verificação imperativa

O service verifica regras como documento já cadastrado e lança `BadRequestException` com mensagem de negócio. Também pode exigir campos obrigatórios, rejeitar registro relacionado inativo e verificar se um registro relacionado pertence ao titular informado.

Uma dependência de validação declarada no build não garante que suas anotações estejam em uso. Confirme o mecanismo efetivamente executado pelos fluxos do módulo.

Cadastros simples podem montar a entidade sem validação explícita de obrigatoriedade no service. Nesses casos, verifique se as restrições necessárias existem no banco ou se a entrada precisa de validação no servidor.

### Regras de estado e duplicidade

Regras que dependem do estado persistido costumam ficar no service:

- recurso ausente: `NotFoundException`;
- transição de status inválida: `BadRequestException`;
- documento duplicado: `ConflictException`, quando o projeto define essa exceção.

### Coerência entre camadas

O frontend e o backend podem aplicar limites diferentes ao mesmo campo, por exemplo quando um exige valor maior que zero e o outro aceita zero. Padrão recomendado: aplique o mesmo limite nas duas camadas.

## 2. Tratamento de exceções

O tratamento pode ser centralizado em um handler anotado com `@ControllerAdvice`.

| Exceção | HTTP | Uso |
| --- | --- | --- |
| `NotFoundException` | 404 | Registro ausente |
| `NoSuchElementException` | 404 | Elemento ausente, quando o handler trata essa exceção |
| `BadRequestException` | 400 | Entrada ou regra inválida |
| `ConflictException` | 409 | Conflito, quando o projeto define essa exceção |
| `ValidatorException` | 400, com erros por campo | Falha de validação |
| `AccessDeniedException` | 403 | Acesso negado |
| Violação de unicidade `23505` | 400, com mensagem associada à constraint | Quando o handler reconhece a violação |
| `Exception` | 500, com mensagem genérica | Erro inesperado |

O corpo comum pode conter `message` e `timestamp`. Erros de validação podem acrescentar `errors` por campo, usados pelo frontend para aplicar mensagens aos campos pelo `fieldName`.

O tratamento genérico pode procurar `ValidatorException` na cadeia de causas antes de responder 500, porque proxies podem encapsular essa exceção.

Obrigatório: lance as exceções que o handler do projeto associa ao status adequado.

Abordagem a evitar: lançar exceções fora desse contrato para situações previstas, como `IllegalArgumentException` para arquivo inválido ou `jakarta.ws.rs.NotFoundException` para arquivo ausente. Essas exceções podem chegar ao tratamento genérico e resultar em HTTP 500.

Contrato específico de consultas: falhas de negócio podem retornar HTTP 200 com `uid`, `codigo` e `mensagem` no corpo, para preservar compatibilidade com consumidores de um contrato anterior. Use essa forma somente nos endpoints que seguem esse contrato.

Um controller pode devolver `ResponseEntity.of(Optional)`. Um `Optional` vazio produz 404 sem o corpo padrão de erro. Ao usar essa forma, considere que o corpo difere do contrato dos demais erros.

## 3. Segurança na implementação de endpoints

A configuração de autenticação, a integração com Keycloak e a conversão de tokens pertencem à Skill [spring-security-keycloak](../../spring-security-keycloak/SKILL.md), conforme os limites descritos no [SKILL.md](../SKILL.md#limites-com-outras-skills).

Aplicações podem atuar como resource server OAuth2 com JWT do Keycloak, sessão stateless e segurança de método habilitada. Outras podem autenticar clientes por usuário e senha em headers, JWT interno ou certificado. Siga o mecanismo da aplicação alterada.

### Autorização por autoridade

`@PreAuthorize` declara as autoridades aceitas:

```java
@GetMapping
@PreAuthorize("hasAnyAuthority('cadastro-read')")
public ResponseEntity<Collection<CadastroResponse>> getAll(CadastroSearchRequest requestEntity) {
    return ResponseEntity.ok(this.service.getAll(requestEntity));
}
```

Autoridades de leitura e escrita podem ser separadas por recurso, como `cadastro-read` e `cadastro-write`. As expressões também podem aceitar autoridades administrativas.

Obrigatório: declare a autorização de cada operação protegida no backend. Endpoints sem declaração específica ficam sujeitos apenas à regra geral da cadeia de segurança, que costuma exigir autenticação.

Abordagens a evitar:

- upload, download e exclusão de anexos sem `@PreAuthorize`;
- rotas internas que exigem somente autenticação quando a operação precisa de autoridade específica;
- consulta e regeneração de credencial de integração autorizadas por expressão que aceita autoridades de leitura, quando a consulta devolve segredo.

Padrão recomendado: operações que alteram dados ou revelam credenciais exigem a autoridade correspondente à escrita ou à administração dessa credencial.

### Autorização por vínculo com o recurso

O controller pode combinar autoridades com a verificação de vínculo:

```java
private static final String AUTHORITIES_OWN =
        AUTHORITIES
                + " || (@usuarioAutenticadoResource.validateUsuarioCadastro(#id)"
                + " && hasAnyAuthority('admin-cadastro', 'cadastro-dados-read', 'cadastro-dados-write'))";
```

A consulta por identificador pode usar `@PostAuthorize` para verificar o vínculo do recurso retornado.

Abordagem a evitar: operação de alteração que aceita autoridade administrativa e não aplica a verificação de vínculo presente nas demais operações do mesmo recurso.

Obrigatório: quando uma operação acessa um recurso pertencente a um titular, aplique a verificação de vínculo usada pelas demais operações desse recurso.

### Endpoints públicos

Endpoints liberados na configuração de segurança ficam acessíveis sem autenticação. Endpoints públicos que devolvem dados cadastrais, incluindo documentos pessoais, expõem essas informações a quem alcançar a API.

Libere um endpoint sem autenticação somente quando esse acesso fizer parte do requisito, e limite a resposta aos dados necessários.

### Credenciais

Arquivos de configuração local versionados podem conter senhas e segredos. Abordagem a evitar: manter esses valores em arquivos versionados.

Obrigatório: mantenha credenciais fora dos arquivos versionados. Use variáveis de ambiente ou o mecanismo de segredos adotado pelo ambiente.
