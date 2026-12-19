---
schema: 1
depot: obsidianmd/obsidian-skills
source_readme_sha: 7aaadc1a7af1fbcb
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: adopter
---

# obsidianmd/obsidian-skills

> Sept skills d'agent pour écrire du Markdown Obsidian, des Bases, des canvas et piloter un coffre.

## Le problème
Un agent ne connaît pas toujours la syntaxe propre à Obsidian (wikilinks, callouts, propriétés, Bases) et la produit de travers.

## Ce que ça fait vraiment
Le dépôt fournit des skills suivant la spécification Agent Skills : obsidian-markdown, obsidian-bases, json-canvas, obsidian-cli, obsidian-headless, defuddle (extraction de Markdown propre depuis des pages web) et knap (modèles Markdown depuis JSON ou CSV). Installables en plugin pour Claude, Codex, Cursor, Kiro, Hermes, OpenClaw et d'autres.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Agent (Claude Code, Codex...)"] --> P["plugin obsidian"]
  P --> S["plugins/obsidian/skills/"]
  S --> M["obsidian-markdown"]
  S --> B["obsidian-bases"]
  S --> C["obsidian-cli"]
  S --> D["defuddle"]
```

## Essayer
```bash
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
npx skills add https://github.com/obsidianmd/obsidian-skills
```

## Coût et pièges
Gratuit. La licence n'est pas déclarée dans le catalogue. Le skill obsidian-cli suppose Obsidian et son CLI installés ; il ne marche pas dans le cloud de Muse.

## Ce que ce n'est pas
Ce n'est pas Obsidian lui-même. Ce n'est pas un moteur de recherche dans le coffre : ce sont des instructions pour l'agent.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter si ton coffre de notes est dans Obsidian : source officielle, installation en deux commandes, et ça fiabilise ce que l'agent écrit.

