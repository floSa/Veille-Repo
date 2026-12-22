---
schema: 1
depot: NASA-AMMOS/plandev-ui
source_readme_sha: ca74b7c67d0ed404
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# NASA-AMMOS/plandev-ui

> **Client web** de PlanDev (ex-Aerie), la planification de missions spatiales de la NASA.

## Le problème
Modéliser, simuler et planifier une mission demande une interface dédiée.

## Ce que ça fait vraiment
Application SvelteKit : routes, composants et stores échangent avec le backend PlanDev.
Testée de bout en bout avec Playwright.
L'ancien nom Aerie subsiste par endroits.

## Comment c'est branché
```mermaid
flowchart TD
  R["src/routes"] --> C["src/components"]
  C --> S["src/stores"]
  S --> U["src/utilities"]
  U --> T["src/types"]
  E["e2e-tests"] --> R
```

## Essayer
```sh
nvm use
npm install
npm run dev
```

## Coût et pièges
Node, Java, Docker et un clone local du backend PlanDev sont requis.

## Ce que ce n'est pas
Pas utilisable sans le backend.
L'édition de séquences relève d'un produit distinct, SeqDev.

## Alternatives
Non documenté.

## Pour toi
À ignorer : outil métier de mission spatiale, sans brique data ou IA.

