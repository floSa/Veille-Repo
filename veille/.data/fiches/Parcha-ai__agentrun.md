---
schema: 1
depot: Parcha-ai/agentrun
source_readme_sha: 10b0fbdd11280da9
ecrite_le: 2026-12-19
nature: service
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [télémétrie]
verdict: surveiller
---

# Parcha-ai/agentrun

> Plateforme open source qui ajoute apprentissage, exécution durable et console de contrôle à des agents de code.

## Le problème
Un agent refait à chaque exécution la même exploration (API, docs, plan) et tu paies chaque jeton ; un crash perd le run.

## Ce que ça fait vraiment
Serveur, store (SQLite ou Postgres) et runners au-dessus de Claude Code, Codex, OpenCode ou pi. Après assez de runs, l'agent garde corrections et workflows compilés dans un dossier git. Les runs reprennent après un crash. Approbations, plafonds de dépense, console, déclencheurs, sept modèles d'agents. Calcul fourni par Docker, Daytona, E2B, Modal, navigateur.

## Comment c'est branché
```mermaid
flowchart LR
  A[Console / CLI / API] --> B[Server /v2]
  B --> C[Store SQLite ou Postgres]
  D[Runners] -->|claim runs| C
  D --> E[Hands: dossier de run + computer]
```

## Essayer
```bash
npx @parcha/agentrun
npx @parcha/agentrun agents create --body @agent.json
npx @parcha/agentrun runs start notes --wait --body '{"input": {"content": "..."}}'
```

## Coût et pièges
Node 24.22.3 ou plus, macOS ou Linux. Clé de modèle (OpenRouter, Anthropic, OpenAI) ou connexion ChatGPT ; sandbox distants facturés par leurs fournisseurs. Compteurs anonymes, désactivables avec `AGENTRUN_TELEMETRY=0`.

## Ce que ce n'est pas
Pas un framework d'agents : il enveloppe un agent existant. Les chiffres de coût (180 à 6 451 dollars, 0,18 dollar la revue) sont ceux des auteurs, non vérifiés ici. 200 issues ouvertes.

## Alternatives
Aucune alternative nommée dans le README, hors Greptile cité comme point de comparaison payant.

## Pour toi
À surveiller : l'exécution durable, le suivi des coûts et l'apprentissage par agent répondent à des besoins MLOps réels ; attends que la base mûrisse avant de t'y engager.

