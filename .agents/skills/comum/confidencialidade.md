# Política de confidencialidade, anonimização e proteção das fontes

Esta política é obrigatória para todas as Skills existentes e futuras, para a documentação da biblioteca, para os relatórios de análise e para os artefatos e respostas produzidos por agentes que utilizem este repositório.

O conhecimento técnico obtido de projetos consultados deve permanecer aproveitável em Skills independentes, sem revelar a identidade, a origem ou informações que permitam reconhecer esses projetos.

## 1. Não identificação das fontes

Não mencione nem revele:

- nomes dos projetos utilizados como referência;
- nomes de repositórios, empresas, organizações, clientes ou produtos;
- identificadores internos, nomes de módulos, aplicações ou funcionalidades exclusivas;
- nomes de pacotes, remotos Git, branches, autores ou usuários associados às fontes;
- caminhos absolutos ou estruturas de diretórios que permitam identificar a origem;
- informações comerciais, operacionais ou internas encontradas nos projetos;
- nomes de arquivos ou documentos internos que identifiquem a origem.

A restrição vale para respostas conversacionais, comentários de código, exemplos, documentação técnica, relatórios, arquivos Markdown, nomes de arquivos, metadados, mensagens de commit e demais artefatos gerados.

A substituição dos nomes por identificadores genéricos não basta quando o restante do conteúdo ainda permite identificar a origem. Combinações de domínio de negócio, inventários de módulos, árvores de diretórios, endpoints exclusivos, integrações com parceiros e nomes de classes específicos também devem ser generalizados quando permitirem reconhecer a fonte.

Nomes de tecnologias, frameworks e bibliotecas de uso público, como Java, Spring Boot, PostgreSQL e Keycloak, podem ser citados como conhecimento técnico. A citação não deve associá-los a um projeto, empresa ou produto de referência.

## 2. Anonimização do conhecimento

Transforme o conhecimento extraído das fontes em orientações técnicas genéricas e independentes.

- Descreva o padrão diretamente e explique quando utilizá-lo, sem dizer em qual projeto ele foi encontrado.
- Use exemplos genéricos no lugar de nomes reais de módulos.
- Use nomes fictícios e semanticamente apropriados no lugar de identificadores internos, como `Recurso`, `Cadastro` ou `Cliente`.
- Apresente caminhos apenas quando forem necessários para explicar uma convenção técnica, e use uma forma genérica.

A anonimização deve preservar as informações técnicas importantes. As Skills devem continuar apresentando:

- diferentes abordagens arquiteturais;
- vantagens e limitações de cada abordagem;
- critérios para escolha entre alternativas;
- convenções de implementação;
- exemplos técnicos aplicáveis;
- contextos em que cada abordagem é recomendada ou deve ser evitada.

## 3. Independência da documentação

Apresente a biblioteca como um repositório independente de conhecimento técnico.

Não atribua padrões, decisões arquiteturais ou implementações aos projetos utilizados como referência. A documentação deve apresentar o conhecimento como parte das diretrizes técnicas da própria biblioteca.

Evite formulações que indiquem origem, como “encontrado no projeto X”, “conforme o relatório de origem” ou links para documentos que identifiquem uma fonte.

## 4. Proteção dos projetos de referência

Os projetos de referência são exclusivamente fontes de consulta.

- Nunca modifique seus arquivos.
- Nunca crie arquivos dentro deles.
- Nunca altere configurações, dependências ou estruturas.
- Não execute operações destrutivas.
- Não exponha caminhos ou identificadores internos.
- Utilize seus conteúdos somente para análise e extração de conhecimento técnico.

Trabalhe nos arquivos desta biblioteca quando a tarefa for atualizar Skills ou documentação.

## 5. Precedência e resolução de conflitos

Quando orientações divergirem, aplique esta ordem, da maior para a menor precedência:

1. Segurança, confidencialidade e integridade dos dados.
2. Solicitação explícita do usuário na tarefa atual.
3. Regras e convenções existentes no repositório e no módulo em questão.
4. Diretrizes específicas da Skill aplicável.
5. Recomendações gerais de engenharia de software.

Quando houver conflito entre convenções existentes e recomendações da Skill, priorize o contexto real do projeto.

Se o conflito envolver uma mudança arquitetural relevante, quebra de contrato, segurança ou alteração significativa de comportamento, apresente o conflito e solicite confirmação antes de prosseguir.

A anonimização e a confidencialidade não podem ser ignoradas em razão de uma solicitação técnica comum. Um pedido para implementar, documentar ou explicar uma funcionalidade não autoriza revelar as fontes de referência.

Quando uma regra documentada do projeto divergir do código implementado, registre a divergência. Considere o código como descrição do comportamento atual, salvo se a solicitação pedir a adequação à regra documentada.

## 6. Padrões observados e padrões recomendados

As Skills devem distinguir:

| Classificação | Significado |
| --- | --- |
| Padrão observado | Abordagem identificada durante a análise das fontes. Descreve uma forma existente e orienta a consistência com o contexto em que ela aparece. |
| Padrão recomendado | Abordagem considerada adequada para determinado contexto. |
| Alternativa válida | Outra abordagem tecnicamente aceitável, cuja escolha depende do contexto. |
| Abordagem a evitar | Implementação que apresenta riscos ou desvantagens relevantes. |
| Obrigatório | Regra que deve ser cumprida no escopo indicado, respeitada a precedência desta política. |

Não transforme automaticamente um padrão observado em regra obrigatória.

Não introduza bibliotecas, frameworks, ferramentas ou padrões arquiteturais sem verificar se são compatíveis com o contexto, as versões e as dependências do projeto.

## 7. Qualidade e manutenção de código

Ao implementar ou revisar código, avalie, quando aplicável:

- consultas N+1 e outros problemas de desempenho;
- exposição desnecessária de propriedades internas;
- métodos excessivamente extensos ou com múltiplas responsabilidades;
- duplicação de regras de negócio;
- acoplamento desnecessário;
- abstrações prematuras ou excessivas;
- complexidade desnecessária;
- impactos sobre contratos existentes;
- compatibilidade com versões e dependências utilizadas;
- tratamento de concorrência e consistência transacional.

Considere o contexto existente. Não proponha refatorações sem necessidade relacionada à tarefa ou a um risco relevante.

## 8. Transações e consistência

Nas orientações de backend e persistência, considere:

- definição adequada das fronteiras transacionais;
- consistência entre múltiplas operações de gravação;
- chamadas externas dentro de transações;
- efeitos colaterais não reversíveis;
- concorrência entre operações;
- controle otimista ou pessimista de concorrência quando necessário;
- estratégias de recuperação em caso de falha parcial.

Não aplique soluções complexas sem necessidade comprovada. Preserve o mecanismo transacional já adotado pelo projeto quando ele atender à operação.

## 9. Integridade das referências e documentação

Ao criar ou atualizar Skills:

- verifique se os arquivos referenciados existem;
- valide os caminhos relativos;
- mantenha os links das Skills apontando para arquivos dentro de `.agents/skills/`, incluindo a documentação compartilhada em `.agents/skills/comum/`, para que continuem válidos após a instalação;
- evite referências quebradas, inclusive âncoras inexistentes;
- identifique contradições entre documentos;
- mantenha os metadados consistentes, com o campo `name` igual ao nome da pasta da Skill;
- preserve a compatibilidade com o formato Agent Skills, incluindo o frontmatter com `name` e `description`;
- evite referências diretas aos projetos de origem.

Os relatórios internos de análise também seguem esta política. Quando for necessário manter evidências para rastreabilidade técnica, use identificadores genéricos, como `Fonte A`, sem revelar nomes ou caminhos reais e sem manter detalhes que identifiquem a origem.

## 10. Aplicação

A política completa fica neste arquivo. Os demais documentos e as Skills devem apontar para ela, sem duplicar todo o conteúdo.

Antes de concluir uma alteração na biblioteca, verifique se os arquivos criados ou modificados respeitam estas regras e se os links internos continuam válidos.
