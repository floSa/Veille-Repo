# nextlevelbuilder/ui-ux-pro-max-skill

> Skill for coding assistants that generates a complete UI/UX design system from a product brief.

## The problem
Coding agents produce generic interfaces, with no coherent choice of style, palette, typography or accessibility guardrails.

## What it actually does
A Python script (`search.py`) queries local CSV databases (styles, palettes, fonts, 194 rules by product type) with BM25 ranking. It outputs a design system: page pattern, style, colors, typography, anti-patterns, checklist. An npm CLI installs the skill for about thirty assistants. There is also a paid premium version, outside the repository.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Demande UI"] --> B["search.py"]
  B --> C["Bases CSV : styles, palettes, polices"]
  C --> D["Moteur de règles BM25"]
  D --> E["Design system généré"]
  E --> F["Code de l'agent"]
```

## Trying it
```bash
npm install -g ui-ux-pro-max-cli
cd /path/to/your/project
uipro init --ai claude
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"
```

## Cost and gotchas
Free, no API key. Python 3 required for the script, Node for the CLI. The CLI is called `ui-ux-pro-max-cli`: the old `uipro-cli` is outdated.

## What it is not
Not an interface generator: it produces recommendations, it does not rewrite the application. Brand, logo and asset features are in the premium offer. The video demo is not a test of the skill.

## Alternatives
- kaankiziltug/logo-design-skill: if the need is visual identity, not the interface (another repository in this batch, not cited by the README).

## For you
Worth watching: useful if you prototype front ends with an agent, of little relevance for data / MLOps work where the interface is not the subject.
