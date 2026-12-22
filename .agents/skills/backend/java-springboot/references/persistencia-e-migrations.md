# Persistência, consultas e migrations

Referência da Skill [java-springboot](../SKILL.md).

As convenções listadas como observadas descrevem alternativas de implementação. Siga a convenção do módulo alterado.

Os detalhes de PostgreSQL estão na Skill [postgresql](../../../database/postgresql/SKILL.md). Os detalhes de migrations com Liquibase estão na Skill [liquibase](../../../database/liquibase/SKILL.md). Os detalhes de modelagem estão na Skill [database-modeling](../../../database/database-modeling/SKILL.md). Os detalhes de desempenho de banco estão na Skill [database-performance](../../../database/database-performance/SKILL.md). Esta referência registra as convenções de persistência necessárias à implementação em Spring Boot.

## 1. Tecnologias observadas

Backends Java com Spring Boot podem usar Spring Data JPA, Hibernate e PostgreSQL. JDBC também pode ser usado em consultas SQL específicas.

Organizações de banco observadas como alternativas:

| Organização | Descrição |
| --- | --- |
| Banco acessado pela API | A API de negócio acessa o PostgreSQL. Um módulo de processamento chama essa API por cliente HTTP, sem acessar o banco diretamente. |
| Várias fontes de dados | A aplicação configura mais de uma fonte PostgreSQL, separadas por finalidade. |
| Um banco com schema por contexto | Um PostgreSQL contém um schema para cada contexto do monólito modular. |

## 2. Entidades

Convenções recorrentes:

- `@Entity` e `@Table(name = "tb_...")`;
- Lombok para getters, setters, construtores e builder;
- colunas nomeadas com `@Column`;
- datas com `OffsetDateTime` em parte das entidades.

| Aspecto | Alternativas observadas | Exemplo |
| --- | --- | --- |
| Nome da classe | Nome do conceito nas aplicações em camadas; sufixo `Entity` nos módulos hexagonais | `Cadastro`; `CadastroEntity` |
| Identificador UUID gerado pela aplicação | `@GeneratedValue(strategy = GenerationType.UUID)` | entidades de negócio |
| Identificador UUID v7 gerado pelo banco | `DEFAULT uuidv7()` no SQL; `@Generated(event = EventType.INSERT)` e `insertable = false` na entidade | entidades cujo identificador é gerado pelo banco |
| Identificador UUID v7 gerado pelo Hibernate | `@UuidGenerator(style = UuidGenerator.Style.VERSION_7)` | entidades de token |
| Identificador numérico | `Long` ou `Integer`, com sequência ou identidade | tabelas de referência, como estados e municípios, ou tabelas com sequência própria |
| Schema | `@Table(name = "...", schema = "...")` | entidades em banco com schema por contexto |
| Controle otimista | `@Version` | entidades com coluna de versão |
| Datas de criação e atualização | `@CreationTimestamp` e `@UpdateTimestamp` | entidades com auditoria de datas |
| Enum com código curto | `MapperEnum` e `@MapperEnumDBConverter`, coluna `CHAR(1)` | `StatusEnum`, com `ACTIVE("A")` e `INACTIVE("I")` |

Obrigatório: siga o tipo e a forma de geração do identificador usados pela tabela e pelas entidades do mesmo módulo. Preserve os nomes de tabelas e colunas existentes.

Exemplo de entidade hexagonal, com nomes fictícios:

```java
@Entity
@Table(name = "tb_cadastro", schema = "cadastro")
public class CadastroEntity implements Serializable {

    @Id
    @Generated(event = EventType.INSERT)
    @Column(name = "id", nullable = false, updatable = false, insertable = false)
    private UUID id;

    @Column(name = "status", nullable = false)
    private CadastroStatus status;

    @Version
    @Column(name = "versao", nullable = false)
    private Integer versao;

    @CreationTimestamp
    @Column(name = "dt_criacao", nullable = false)
    private OffsetDateTime dataCriacao;
}
```

## 3. Relacionamentos

| Alternativa válida | Contexto |
| --- | --- |
| Coluna com o identificador do registro relacionado, sem associação JPA | Entidades que guardam identificadores como `cadastroId`, enquanto o banco mantém as chaves estrangeiras. |
| Associação JPA dentro do mesmo agregado ou schema | Entidade com `@OneToOne` para endereço e `@OneToMany` para contatos. Tabelas associativas podem usar `@EmbeddedId`, `@ManyToOne(fetch = FetchType.LAZY)` e `@MapsId`. |
| Identificador para referência a outro contexto | Entidade que guarda como `UUID` os identificadores de registros pertencentes a outros contextos. |

Use a forma adotada pelas entidades relacionadas no módulo.

Padrão recomendado: mantenha a obrigatoriedade declarada na entidade coerente com a definição da coluna na migration. Divergências entre `nullable = false` na entidade e ausência de `NOT NULL` no script, ou o inverso, são pontos de revisão.

## 4. Consultas e Specifications

Filtros dinâmicos usam Spring Data Specifications.

Cada método devolve o predicado quando o filtro está preenchido e `null` quando está ausente. O chamador combina os métodos com `Specification.where(...).and(...)`.

```java
@UtilityClass
public class CadastroSpecification {

    public static Specification<Cadastro> nomeLike(String nome) {
        return (root, query, criteriaBuilder) -> {
            if (StringUtils.isNotBlank(nome)) {
                return criteriaBuilder.like(
                        criteriaBuilder.upper(root.get(Cadastro_.nome)),
                        "%%%s%%".formatted(nome).toUpperCase());
            }
            return null;
        };
    }
}
```

| Referência ao atributo | Classificação |
| --- | --- |
| Metamodelo gerado, como `Cadastro_.nome` | Padrão recomendado quando o projeto gera o metamodelo. A compilação verifica o nome do atributo. |
| Nome textual, como `root.get("usuario")` | Alternativa observada. O nome textual deixa de ser verificado na compilação quando o atributo muda. |

Em Specifications existentes que usam nomes textuais, preserve a forma local ao alterar o mesmo filtro, salvo se a mudança para o metamodelo fizer parte da solicitação.

Outras formas de consulta observadas:

- métodos derivados, como `existsByDocumento`;
- JPQL com `@Query`;
- consulta nativa com `UNACCENT`;
- JDBC com `NamedParameterJdbcTemplate`.

Uma Specification pode definir a ordenação da consulta e ignorar consultas de contagem.

Padrão recomendado: aplique filtros de escopo de acesso a partir do usuário autenticado. Abordagem a evitar: definir o escopo por titular somente com o identificador recebido na requisição do cliente.

Padrão observado: listagens podem devolver coleções completas filtradas, sem `Pageable` ou `PageRequest`.

Padrão recomendado: avalie paginação em listagens novas que possam crescer, quando o contrato esperado pelos consumidores permitir essa mudança.

## 5. Transações e sessão

As escritas observadas usam `@Transactional` com rollback para `Throwable`:

- `jakarta.transaction.Transactional(rollbackOn = Throwable.class)`;
- `@Transactional(rollbackFor = Throwable.class)` de `org.springframework.transaction.annotation.Transactional`.

A delimitação das transações, a propagação dos listeners, `open-in-view`, o controle de concorrência e as integrações externas estão detalhados em [transações, concorrência e integrações](transacoes-concorrencia-e-integracoes.md).

## 6. Migrations

O Liquibase é uma ferramenta comum de migração em aplicações Spring Boot. Uma aplicação pode não incluir Liquibase e usar `hibernate.ddl-auto: none` quando a evolução do esquema pertence a outra aplicação responsável pelo mesmo banco.

Organizações observadas:

| Organização | Descrição |
| --- | --- |
| Master único com SQL e rollback | Migrations YAML referenciam SQL de alteração e de rollback. Os nomes podem combinar data e descrição. Cargas por ambiente podem usar `contextFilter`. |
| Um master por banco | Aplicações com várias fontes de dados mantêm um changelog mestre para cada banco. |
| Migrations por módulo | O master fica no módulo de composição e inclui migrations de plataforma, de eventos e de cada contexto. Os arquivos ficam nos recursos do módulo correspondente. O Liquibase pode usar usuário próprio, separado do usuário da aplicação. |

Obrigatório:

- Registre alterações de esquema na ferramenta e no local de migrations usados pela aplicação responsável pelo banco.
- Preserve migrations já aplicadas. Registre uma mudança posterior em uma nova migration.
- Siga o padrão de nomes e a presença de rollback usados pelo projeto.

Padrão recomendado: mantenha as restrições de unicidade e de chave estrangeira no banco quando a regra exigir integridade. O tratamento de violação de unicidade pode converter o erro em resposta de negócio, por exemplo para o estado SQL `23505`.
