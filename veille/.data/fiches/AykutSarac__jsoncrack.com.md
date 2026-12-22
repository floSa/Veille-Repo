---
schema: 1
depot: AykutSarac/jsoncrack.com
source_readme_sha: 879d1a0688515477
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# AykutSarac/jsoncrack.com

> **Éditeur et visualiseur** qui transforme JSON, YAML, CSV ou XML en graphes interactifs.

## Le problème
Un JSON imbriqué de plusieurs niveaux est illisible en texte brut.

## Ce que ça fait vraiment
Affiche les données en graphe ou en arbre, convertit entre formats et valide.
Génère types TypeScript, Go, Kotlin, Rust et JSON Schema.
Exécute des requêtes jq et JSON path, exporte en PNG, JPEG ou SVG.
Le traitement est local d'après le README ; existe aussi en extension VS Code et Chrome.

## Comment c'est branché
```mermaid
flowchart TD
  A["Next.js Pages"] --> B["Layout Components"]
  B --> E["Editor"]
  B --> G["GraphView"]
  E --> R["Reaflow"]
  E --> MO["Monaco Editor"]
  E --> S["store"]
```

## Essayer
```bash
git clone https://github.com/AykutSarac/jsoncrack.com.git
cd jsoncrack.com
pnpm install
pnpm dev:www
```

## Coût et pièges
En local : Node 24 et pnpm 10, ou Docker dans `apps/www`. Le nombre de nœuds est limité, réglable par `NEXT_PUBLIC_NODE_LIMIT`.

## Ce que ce n'est pas
Pas un outil d'analyse de gros volumes : la limite de nœuds s'applique. Lire `LICENSE` avant de redistribuer le code.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pratique pour comprendre la structure d'une réponse d'API, inutile sur de grands jeux de données.

