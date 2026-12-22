---
schema: 1
depot: tinacms/tinacms
source_readme_sha: 68d798c23078a014
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# tinacms/tinacms

> **CMS headless adossé à Git, pour éditer visuellement des contenus Markdown et JSON.**

## Le problème
Les contributeurs non techniques ne savent pas modifier des fichiers Markdown dans un dépôt.

## Ce que ça fait vraiment
Gère Markdown, MDX, JSON et YAML, les expose par une API GraphQL avec références entre documents, et propose un aperçu en direct optionnel. Monorepo pnpm avec des exemples Astro, Next, SvelteKit et Hugo.

## Comment c'est branché
```mermaid
flowchart TD
  NEXT["examples/next"] --> TINA["packages/tinacms"]
  ASTRO["examples/astro"] --> TINA
  TINA --> INT["packages/@tinacms"]
  V4["packages/v4"] --> INT
  CTA["packages/create-tina-app"] --> NEXT
  PW["playwright/tina-playwright"] --> TINA
```

## Essayer
```bash
npx create-tina-app@latest
```

## Coût et pièges
Le dépôt est sous Apache-2.0 ; le service TinaCloud mentionné a ses propres conditions, non détaillées ici. Une v4 est en préparation.

## Ce que ce n'est pas
Pas une base de données de contenu classique : la source reste des fichiers. Pas un générateur de site à lui seul.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder en tête si une équipe non technique doit éditer une documentation versionnée ; aucun apport direct en ML.

