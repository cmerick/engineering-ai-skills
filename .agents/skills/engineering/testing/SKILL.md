---
name: testing
description: Orienta a estratégia, a criação, a manutenção, a execução e a revisão de testes automatizados de software, independentemente da linguagem e do framework. Utilize ao definir quais comportamentos testar, escolher entre testes unitários, de integração e de ponta a ponta, criar testes para comportamento novo ou alterado, testar regras, validação, autorização, persistência, contratos e falhas, usar simulações de dependências, preparar dados de teste, investigar testes instáveis ou falhos, avaliar cobertura ou informar os resultados e as limitações da execução dos testes.
---

# Testes

## Objetivo

Planejar, escrever, manter e executar testes automatizados que verifiquem o comportamento do software e deem confiança nas alterações, seguindo as ferramentas e as convenções do projeto.

Esta Skill trata da estratégia geral de testes. As práticas específicas de cada tecnologia ficam nas Skills especializadas indicadas em [Limites com outras Skills](#limites-com-outras-skills). A avaliação dos testes durante a revisão de alterações pertence à Skill [Revisão de código](../code-review/SKILL.md).

Siga a [política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md). Apresente as orientações como diretrizes desta biblioteca e use exemplos com nomes genéricos. Não identifique projetos consultados como referência.

## Quando utilizar

- Definição dos comportamentos que precisam de teste em uma alteração.
- Escolha do tipo de teste adequado a cada comportamento.
- Criação ou atualização de testes para comportamento novo ou alterado.
- Criação de teste que reproduz um defeito antes da correção.
- Testes de regras de negócio, validação, autorização, persistência e contratos.
- Testes de caminhos de falha, compensação e integração externa.
- Uso de simulações de dependências e preparação de dados de teste.
- Investigação de testes que falham ou que apresentam resultados instáveis.
- Avaliação da cobertura de testes.
- Execução dos testes e apresentação dos resultados.

## Pré-requisitos e contexto

Antes de criar ou alterar testes:

1. Entenda o comportamento esperado da alteração e suas regras.
2. Identifique a aplicação e o módulo alterados.
3. Identifique as ferramentas de teste e as dependências de teste já disponíveis no projeto.
4. Identifique os tipos de teste existentes no módulo, como unitários, de integração e de verificação de estrutura.
5. Localize testes de comportamentos semelhantes e observe organização, nomes, preparação de dados e simulações.
6. Identifique os comandos de execução dos testes, do build, do lint e da verificação de tipos.
7. Identifique a configuração de cobertura e suas exclusões, quando existir.
8. Confira se as regras internas sobre testes correspondem aos testes presentes no código.

Siga as ferramentas e o tipo de teste usados pelo módulo. Não introduza dependências de teste novas sem verificar compatibilidade com o projeto e necessidade da alteração.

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

## Comportamentos a testar

Obrigatório: crie ou atualize testes para o comportamento novo ou alterado, seguindo o tipo de teste usado no módulo. A ausência de testes em uma aplicação existente não dispensa testes para comportamento novo ou alterado.

Padrões recomendados:

- Cubra o caminho de sucesso e as falhas previstas pela regra.
- Cubra condições de limite, valores ausentes e entradas inválidas relevantes.
- Ao corrigir um defeito, crie um teste que reproduza o defeito e confirme que ele passa depois da correção.
- Cubra as regras de autorização alteradas, incluindo acesso permitido e acesso negado.
- Cubra os caminhos de falha de operações que combinam transação, compensação ou integração externa.
- Cubra contratos alterados, como respostas de API e eventos.

Casos comuns por tipo de comportamento:

| Comportamento | Casos a considerar |
| --- | --- |
| Regra de negócio | Resultado esperado, rejeição por regra violada e limites. |
| Validação de entrada | Entradas válidas, campos obrigatórios ausentes, limites e formatos inválidos. |
| Endpoint de API | Sucesso, validação inválida, recurso inexistente, conflito e acesso não autorizado, com os status do contrato. |
| Autenticação e autorização | Requisição sem credencial, credencial inválida, usuário sem permissão, usuário com permissão e acesso a recurso de outro titular. |
| Consulta e listagem | Filtros, ordenação, paginação e resultado vazio. |
| Persistência | Gravação, leitura, restrições de unicidade e conversão entre modelos. |
| Eventos | Publicação do evento e tratamento pelo consumidor, incluindo reprocessamento quando aplicável. |
| Integração externa | Sucesso, falha da integração e compensação. |
| Interface de usuário | Estados de carregamento, sucesso, erro e vazio, e interações do usuário. |

## Tipos de teste

| Tipo | Verifica | Quando usar |
| --- | --- | --- |
| Unitário | Comportamento de uma unidade, como função, classe, service, validador ou objeto de domínio, com dependências simuladas quando necessário. | Regras e cálculos que podem ser verificados isoladamente. |
| Integração | Interação entre componentes e com recursos como framework, banco de dados, serialização HTTP ou segurança. | Comportamentos que dependem dessas integrações. |
| Contrato | Conformidade de requisições, respostas e eventos com o contrato definido. | Contratos consumidos por outros componentes ou aplicações. |
| Estrutura | Dependências entre módulos ou camadas. | Projetos que possuem verificação automatizada da estrutura. |
| Ponta a ponta | Fluxo completo pela perspectiva do usuário ou do consumidor. | Fluxos críticos, quando o projeto adota esse tipo de teste. |

Padrões observados:

- testes unitários com JUnit 5 e Mockito em backends Java;
- testes de funções, schemas e cálculos com Vitest em aplicações TypeScript;
- verificação da estrutura de módulos com Spring Modulith;
- testes de integração com sufixo `IT` em aplicações legadas.

Padrões recomendados:

- Escolha o tipo de teste mais simples que verifique o comportamento de forma confiável.
- Quando o comportamento depender do contexto do framework, da serialização HTTP, da segurança ou do banco, avalie um teste de integração com as dependências já disponíveis no projeto.
- Testes unitários de controller que chamam o método diretamente não executam a segurança aplicada pelo framework. Para verificar a autorização declarada, use um teste que passe pelo mecanismo de segurança.
- Preserve os testes de verificação da estrutura de módulos, quando o projeto os possui.

## Escrita dos testes

Padrões recomendados:

- Nomeie cada teste pelo comportamento verificado.
- Organize o teste em preparação, execução e verificação, seguindo a convenção do projeto.
- Verifique resultados observáveis, como valores retornados, estado persistido, resposta ou erro produzido.
- Verifique interações com dependências quando a interação fizer parte do comportamento esperado, como publicação de evento ou chamada de compensação.
- Mantenha cada teste focado em um comportamento.
- Mantenha os testes independentes entre si e da ordem de execução.
- Use dados de teste fictícios.

Abordagens a evitar:

- testes que executam o código sem verificar o resultado;
- testes que repetem a implementação e passam mesmo quando o comportamento muda de forma incorreta;
- testes que dependem de dados deixados por outros testes;
- testes que dependem da data, do horário, do fuso horário ou de serviços externos sem controle desses fatores;
- desativação, remoção ou enfraquecimento de testes para fazer a suíte passar, sem justificativa relacionada à alteração;
- alteração do resultado esperado de um teste para corresponder a um comportamento incorreto.

## Simulação de dependências

Padrões recomendados:

- Simule dependências externas à unidade testada, como repositories, ports e serviços de integração, quando o módulo adota testes unitários.
- Configure as simulações com os retornos e as falhas necessários ao cenário.
- Use implementações reais quando o comportamento depender delas, como mapeamentos gerados ou serialização.

Abordagem a evitar: simular o próprio componente cujo comportamento está sendo testado.

## Testes de integração e banco de dados

Padrões recomendados:

- Use o banco e a configuração de teste adotados pelo projeto.
- Isole os dados de cada teste, por transação revertida, limpeza ou dados próprios, conforme o mecanismo do projeto.
- Verifique a aplicação das migrations quando a alteração depender do esquema do banco.
- Verifique a persistência de compensações com um teste que exercite a transação, quando essa confirmação for relevante. Um teste unitário com simulações verifica as chamadas de compensação, e a confirmação de que a compensação foi gravada depende da transação em execução.

Não execute testes contra bancos de ambientes compartilhados ou de produção.

## Isolamento e estabilidade

Padrões recomendados:

- Isole estado compartilhado entre testes, como cache, armazenamento local e variáveis globais.
- Em testes de componentes e hooks que usam cache de consultas, forneça uma instância própria do cliente de consultas para cada teste, quando a biblioteca permitir.
- Controle o tempo em testes que dependem de datas.
- Aguarde condições observáveis em comportamentos assíncronos, em vez de esperas fixas.
- Investigue testes instáveis e corrija a causa da instabilidade.

## Dados de teste e segurança

Obrigatório:

- Use dados fictícios nos testes.
- Não inclua credenciais, tokens ou segredos reais em testes, arquivos de dados de teste ou configurações versionadas.
- Não use dados pessoais reais em testes.

## Cobertura

Padrão observado: projetos podem medir cobertura com ferramentas como JaCoCo, com exclusões configuradas para classes como configurações, exceções, mappers, entidades e enums.

Padrões recomendados:

- Use a cobertura como indicador de código não exercitado, e avalie se os comportamentos relevantes estão verificados.
- Ao avaliar a cobertura de uma alteração, verifique também os comportamentos das classes excluídas da medição que a alteração afeta.
- Priorize testes dos comportamentos com maior risco, como regras de negócio, autorização e consistência de dados.

Abordagem a evitar: criar testes apenas para aumentar o percentual de cobertura, sem verificar comportamento relevante.

## Execução

Obrigatório:

1. Identifique o comando de teste do módulo.
2. Execute os testes relacionados à alteração.
3. Quando possível, execute a suíte do módulo ou da aplicação.
4. Execute também o build, o lint e a verificação de tipos aplicáveis.
5. Informe os testes executados, o resultado e os testes não executados, com o motivo.

Padrões recomendados:

- Durante o desenvolvimento, execute primeiro os testes afetados para obter retorno rápido, e execute a suíte mais ampla antes de concluir.
- Quando um teste falhar, identifique se a falha vem da alteração, do próprio teste ou do ambiente antes de modificar o teste.
- Informe falhas existentes antes da alteração separadamente das falhas introduzidas.

Em builds Maven com vários módulos, a execução pode usar o wrapper a partir do agregador, por exemplo `./mvnw test` ou `./mvnw -pl <módulo> -am test`. Em Windows, o wrapper pode ser executado como `mvnw.cmd`. Em projetos Node.js, use os scripts definidos no `package.json`.

## Diretrizes

### Obrigatórias

- Crie ou atualize testes para o comportamento novo ou alterado.
- Siga as ferramentas, os tipos de teste e as convenções do módulo.
- Não desative, remova ou enfraqueça testes para fazer a suíte passar sem justificativa relacionada à alteração.
- Use dados fictícios e mantenha segredos reais fora dos testes.
- Não execute testes contra bancos de ambientes compartilhados ou de produção.
- Execute os testes aplicáveis e informe os resultados, incluindo falhas e testes não executados com o motivo.

### Recomendações

- Cubra sucesso, falhas previstas, limites e autorização.
- Escolha o tipo de teste mais simples que verifique o comportamento com confiança.
- Verifique resultados observáveis.
- Mantenha testes independentes, determinísticos e legíveis.
- Reproduza defeitos com teste antes de corrigi-los.

## Procedimento

1. Entenda o comportamento esperado e identifique as regras envolvidas.
2. Identifique as ferramentas, os tipos de teste e os comandos do módulo.
3. Localize testes semelhantes e siga sua organização.
4. Liste os cenários de sucesso, falha, limite e autorização.
5. Escolha o tipo de teste adequado a cada cenário.
6. Escreva ou atualize os testes.
7. Para correção de defeito, confirme que o teste falha antes da correção, quando for possível executar essa verificação.
8. Execute os testes afetados e depois a suíte aplicável.
9. Investigue falhas e corrija a causa.
10. Informe os testes criados ou alterados, os resultados e as limitações.

## Exemplos

Exemplo fictício de teste unitário de regra em Java, com dependência simulada:

```java
@ExtendWith(MockitoExtension.class)
class CadastroServiceTest {

    @Mock
    private CadastroRepositoryPort repository;

    @InjectMocks
    private CadastroService service;

    @Test
    void registroRejeitaDocumentoJaCadastrado() {
        var dados = new CadastroRegister("Documento fictício", "123");
        when(repository.existePorDocumento("123")).thenReturn(true);

        assertThrows(ConflictException.class, () -> service.registrar(dados));

        verify(repository, never()).salvar(any());
    }
}
```

Exemplo fictício de teste de schema de validação em TypeScript com Vitest:

```ts
import { describe, expect, it } from 'vitest';
import { cadastroSchema } from './cadastroSchema';

describe('cadastroSchema', () => {
  it('aceita cadastro com nome preenchido', () => {
    expect(cadastroSchema.safeParse({ nome: 'Cadastro fictício' }).success).toBe(true);
  });

  it('rejeita cadastro sem nome', () => {
    expect(cadastroSchema.safeParse({ nome: '' }).success).toBe(false);
  });
});
```

Os exemplos seguem ferramentas observadas. Use a ferramenta, a sintaxe e a organização adotadas pelo módulo alterado.

Exemplo fictício de relatório de execução:

| Verificação | Resultado |
| --- | --- |
| Testes do módulo alterado | 42 testes executados, todos passaram. |
| Testes criados | Registro com documento duplicado e registro válido. |
| Verificação de tipos | Concluída sem erros. |
| Teste de integração com banco | Não executado: o banco de teste não estava disponível no ambiente. |

## Validação

- O comportamento novo ou alterado possui testes.
- Os testes cobrem sucesso e falhas previstas relevantes.
- Os testes verificam resultados observáveis.
- Os testes seguem as ferramentas e as convenções do módulo.
- Os testes são independentes e usam dados fictícios.
- Nenhum teste foi desativado ou enfraquecido sem justificativa.
- Os testes executados passam, ou as falhas foram informadas.
- Os testes não executados foram informados com o motivo.
- Build, lint e verificação de tipos aplicáveis foram executados e informados.

## Limites com outras Skills

| Necessidade | Skill |
| --- | --- |
| Testes de backend Java com Spring Boot | [java-springboot: testes](../../backend/java-springboot/references/testes.md) |
| Testes de backend Node.js com TypeScript | [nodejs-typescript](../../backend/nodejs-typescript/SKILL.md#testes) |
| Testes de autenticação e autorização | [spring-security-keycloak](../../backend/spring-security-keycloak/SKILL.md#testes) |
| Testes de interfaces React | [react-typescript](../../frontend/react-typescript/SKILL.md) |
| Testes de aplicações React Native | [react-native-expo](../../frontend/react-native-expo/SKILL.md) |
| Testes de formulários e schemas | [react-hook-form-zod](../../frontend/react-hook-form-zod/SKILL.md) |
| Testes de consultas com TanStack Query | [tanstack-query](../../frontend/tanstack-query/SKILL.md#testes) |
| Testes de casos de uso em módulos hexagonais | [clean-architecture](../../architecture/clean-architecture/SKILL.md#testes) |
| Testes durante a revisão de alterações | [code-review](../code-review/SKILL.md#testes) |
| Testes de contratos de API | [rest-api-design](../../backend/rest-api-design/SKILL.md) |

Consulte o [catálogo de Skills](../../README.md) para verificar quais dessas Skills têm conteúdo elaborado.

## Referências

- [Documentação do JUnit 5](https://docs.junit.org/current/user-guide/)
- [Documentação do Mockito](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [Documentação do Vitest](https://vitest.dev/guide/)
- [Testes do backend Java](../../backend/java-springboot/references/testes.md)
- [Catálogo de Skills](../../README.md)
- [Política de confidencialidade, anonimização e proteção das fontes](../../comum/confidencialidade.md)
- [Padrões da biblioteca](../../comum/standards.md)
