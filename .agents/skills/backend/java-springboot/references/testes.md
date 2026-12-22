# Testes do backend

Referência da Skill [java-springboot](../SKILL.md).

Os tipos de teste listados são padrões observados. Siga o tipo de teste usado pelo módulo alterado.

A estratégia geral de testes pertence à Skill [Testes](../../../engineering/testing/SKILL.md). Esta referência registra práticas de teste para backends Java.

## 1. Cobertura observada

A cobertura pode variar bastante entre aplicações: algumas possuem centenas de métodos de teste, e outras possuem poucos testes ou nenhum.

A ausência de testes em uma aplicação existente não dispensa testes para comportamento novo ou alterado.

## 2. Teste unitário com JUnit 5 e Mockito

Padrão recorrente:

```java
@ExtendWith(MockitoExtension.class)
class CadastroServiceImplTest {

    @Mock
    private CadastroRepositoryPort repository;

    @Mock
    private EventPublisherPort events;

    @Mock
    private CadastroRegisterValidator registerValidator;

    @InjectMocks
    private CadastroServiceImpl service;
}
```

O teste simula as ports e os colaboradores do service e verifica o comportamento do caso de uso.

Um teste de consulta pode simular o serviço de dados, usar a implementação de mapper gerada e verificar sucesso, registro ausente e conflito convertido para o código de retorno. Os nomes dos métodos podem descrever o comportamento, como `sucessoMapeiaResultado`, `naoEncontradoRetornaCodigoDeAusencia` e `conflitoRetornaCodigoDeConflito`.

Padrão recomendado: nomeie os métodos de teste pelo comportamento verificado e cubra o caminho de sucesso e as falhas previstas pela regra.

## 3. Tipos de teste observados

Testes unitários podem cobrir:

- services;
- validadores;
- adapters de persistência;
- adapters externos;
- listeners;
- domínio;
- jobs;
- autorização;
- controllers;
- filtros de autenticação.

Um teste de controller pode instanciar o controller com `@InjectMocks` e chamar o método diretamente.

Testes de processamento em lote podem acompanhar jobs e etapas, como fluxo do job, etapa de divisão e gravação de dados auxiliares.

Aplicações legadas podem possuir testes de integração com sufixo `IT`.

Também pode haver teste de método estático sem Spring nem mocks.

## 4. Verificação de módulos

Nos projetos com Spring Modulith, um teste de aplicação pode executar `ApplicationModules.of(Application.class).verify()` e gerar a documentação dos módulos.

Obrigatório nesses projetos: mantenha essa verificação válida depois de alterar dependências entre módulos.

## 5. Testes de integração

Uma suíte pode ser composta apenas por testes unitários, sem `@WebMvcTest`, `@SpringBootTest`, `@DataJpaTest` ou Testcontainers. Regras internas podem mencionar testes de controller com `@WebMvcTest` que não existem no código; confirme os testes presentes antes de seguir essa descrição.

Regras internas podem orientar testes unitários da camada de aplicação com ports simuladas e testes de etapas e compensações de fluxos orquestrados.

Padrão recomendado: quando o comportamento depender do contexto Spring, da serialização HTTP, das regras de segurança ou de consultas ao banco, avalie um teste que exercite essa integração, usando as dependências de teste já disponíveis no projeto, como `spring-boot-starter-test` e `spring-security-test`.

Comportamentos que justificam essa avaliação:

- rejeição de token inválido;
- autorização de endpoints e verificação de vínculo com o recurso;
- persistência de compensações executadas dentro de transação;
- aplicação das migrations.

Não introduza dependências de teste novas sem verificar compatibilidade com o projeto e necessidade da alteração.

## 6. Cobertura medida

Projetos podem configurar JaCoCo. As exclusões podem incluir configurações, domínio, exceções, mappers, entidades, metamodelos, specifications e enums.

O percentual de cobertura medido considera essas exclusões. Ao avaliar a cobertura de uma alteração, verifique também os comportamentos das classes excluídas que a alteração afeta.

## 7. Execução

Obrigatório:

1. Identifique o comando de teste do módulo.
2. Execute os testes relacionados à alteração.
3. Quando possível, execute a suíte do módulo ou do backend.
4. Informe os testes executados, o resultado e os testes não executados, com o motivo.

Comandos possíveis:

- Em build Maven com vários módulos: `./mvnw test` a partir do agregador, ou `./mvnw -pl <módulo> -am test`.
- Projetos Maven em geral: o ciclo de teste do Maven no módulo alterado.

Em Windows, o wrapper pode ser executado como `mvnw.cmd`.
