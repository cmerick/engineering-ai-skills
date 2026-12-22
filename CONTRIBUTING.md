# Contribuindo

A criação e a manutenção das Skills seguem os [padrões da biblioteca](.agents/skills/comum/standards.md), que reúnem o formato Agent Skills e os critérios de qualidade.

## Criando uma Skill

1. Identifique uma capacidade ou fluxo de trabalho reutilizável.
2. Verifique no [catálogo de Skills](.agents/skills/README.md) e no [roadmap](PROJECT-ROADMAP.md) se a finalidade já pertence a uma Skill existente ou planejada. Quando houver sobreposição, defina os limites entre as Skills antes de escrever o conteúdo.
3. Escolha um nome em letras minúsculas, números e hífens, conforme as regras do campo `name` nos [padrões da biblioteca](.agents/skills/comum/standards.md#frontmatter).
4. Crie a pasta `.agents/skills/<categoria>/<nome-da-skill>/`, usando uma das categorias definidas nos padrões.
5. Adicione um `SKILL.md` usando [.agents/skills/comum/skill-template.md](.agents/skills/comum/skill-template.md). Ajuste os caminhos relativos dos links para a localização da nova Skill e mantenha os destinos dentro de `.agents/skills/`, para que continuem válidos após a instalação.
6. Descreva no campo `description` o que a Skill faz e quando deve ser utilizada.
7. Inclua exemplos e critérios de validação quando forem úteis.
8. Mova conteúdo extenso para `references/` e referencie esses arquivos no `SKILL.md`.
9. Revise se o conteúdo conflita com outra Skill ou com as instruções do projeto.
10. Aplique a [política de confidencialidade, anonimização e proteção das fontes](.agents/skills/comum/confidencialidade.md). Não inclua nomes de projetos de referência, caminhos, pacotes ou identificadores que permitam reconhecer a origem do conhecimento.
11. Registre a Skill no [catálogo de Skills](.agents/skills/README.md).
12. Revise a Skill com os [critérios de qualidade](.agents/skills/comum/standards.md#critérios-de-qualidade).

## Mantendo uma Skill

1. Preserve a finalidade e o nome da Skill. Renomear a pasta exige atualizar o campo `name`, o catálogo e os links de outras Skills e documentos.
2. Atualize o `SKILL.md` e os arquivos de `references/` de forma consistente, sem deixar orientações divergentes entre eles.
3. Atualize a `description` quando mudarem as situações em que a Skill deve ser utilizada.
4. Atualize o catálogo quando mudarem a localização ou a finalidade.
5. Verifique os links relativos depois de mover arquivos ou pastas.
6. Atualize o [README](README.md) quando a mudança alterar a estrutura da biblioteca ou a forma de utilizar as Skills.
7. Revise a Skill alterada com os [critérios de qualidade](.agents/skills/comum/standards.md#critérios-de-qualidade).

## Revisão antes de concluir

Antes de considerar uma criação ou manutenção concluída:

- confira cada item dos [critérios de qualidade](.agents/skills/comum/standards.md#critérios-de-qualidade);
- confirme que os links relativos e as âncoras apontam para destinos existentes;
- confirme que o frontmatter está compatível com o formato Agent Skills;
- releia os arquivos criados ou modificados;
- registre as pendências e as decisões que dependem de aprovação.

## Estrutura opcional

```text
skill-name/
├── SKILL.md
├── references/
├── scripts/
└── assets/
```

Não crie diretórios vazios sem necessidade.
