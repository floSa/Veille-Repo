---
schema: 1
depot: dfinity/gix-components
source_readme_sha: 3597cbcf7db77748
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dfinity/gix-components

> **Composants Svelte** du dapp NNS de l'Internet Computer, en mode maintenance.

## Le problème
Le dapp NNS a besoin d'une interface homogène.

## Ce que ça fait vraiment
Exporte composants, icônes, stores et thèmes clair et sombre.
Un site de démonstration les présente ; tests vitest et Playwright.

## Comment c'est branché
```mermaid
flowchart TD
  S["styles"] --> C["src/lib/components"]
  ST["stores"] --> C
  C --> I["src/lib/index.ts"]
  IC["icons"] --> I
  R["src/routes"] --> C
  E["e2e"] --> R
```

## Essayer
```bash
npm i @dfinity/gix-components
npm run dev
npm run package
```

## Coût et pièges
En maintenance : correctifs critiques seulement.

## Ce que ce n'est pas
Pas un choix pour un nouveau projet : les auteurs le déconseillent.

## Alternatives
Non documenté.

## Pour toi
À ignorer : bibliothèque gelée, déconseillée par ses propres auteurs.

