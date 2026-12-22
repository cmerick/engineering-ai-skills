---
name: skill-name
description: Explique o que esta Skill orienta e em quais situações o agente deve utilizá-la.
---

# Nome da Skill

## Objetivo

Descreva a capacidade que esta Skill fornece ao agente.

## Quando utilizar

Utilize esta Skill quando:

- [Situação concreta 1]
- [Situação concreta 2]

## Pré-requisitos e contexto

- Tecnologias e versões relevantes.
- Informações que o agente deve identificar no projeto antes de agir.
- Dependências ou limitações conhecidas.

## Confidencialidade e precedência

Siga a [política de confidencialidade, anonimização e proteção das fontes](confidencialidade.md). Não mencione projetos de referência nem identificadores que permitam reconhecer sua origem. Em conflitos, aplique a precedência definida nessa política.

## Classificação das orientações

Quando houver mais de uma abordagem, indique se cada uma é padrão observado, padrão recomendado, alternativa válida ou abordagem a evitar. Um padrão observado não se torna obrigatório apenas por ter sido identificado.

## Diretrizes

### Obrigatórias

- [Regra obrigatória e verificável]

### Recomendações

- [Boa prática com justificativa ou contexto]

## Procedimento

1. Inspecione a estrutura e os padrões existentes no projeto.
2. Confirme os requisitos e as restrições relevantes.
3. Execute a atividade seguindo as diretrizes.
4. Revise as alterações realizadas.
5. Execute as validações pertinentes.

## Exemplos

Inclua exemplos curtos e representativos quando ajudarem a aplicar as instruções. Use nomes fictícios e genéricos para recursos, módulos e identificadores.

## Validação

- [Comando ou verificação]
- [Critério de aceite]

## Referências

- [Documentação oficial relevante]
- [Política de confidencialidade, anonimização e proteção das fontes](confidencialidade.md)

Antes de concluir, confirme que os caminhos relativos e as âncoras das referências existem.

## Caminhos relativos dos links

Os links deste template para `confidencialidade.md` são relativos à pasta `comum/`, onde o template está. Ao usar o template em uma Skill, ajuste esses caminhos de acordo com a localização do `SKILL.md`.

Para uma Skill em `.agents/skills/<categoria>/<nome-da-skill>/SKILL.md`, o link para a política fica assim:

```text
../../comum/confidencialidade.md
```

Links para outras Skills, para o catálogo e para a documentação compartilhada também devem ser calculados a partir da pasta da Skill e apontar para arquivos dentro de `.agents/skills/`. Assim, eles continuam válidos depois que as Skills forem instaladas em outro diretório. Remova esta seção do `SKILL.md` criado a partir do template.

O frontmatter deve seguir as regras de `name` e `description` definidas nos [padrões da biblioteca](standards.md#frontmatter).
