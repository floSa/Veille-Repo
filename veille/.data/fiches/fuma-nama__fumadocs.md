---
schema: 1
depot: fuma-nama/fumadocs
source_readme_sha: f5032498f3834e67
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: surveiller
---

# fuma-nama/fumadocs

> **Framework de sites de documentation pour frameworks React et Astro.**

## Le problème
Assembler soi-même un site de documentation React demande navigation, contenu et rendu d'API.

## Ce que ça fait vraiment
Un cœur, deux couches d'interface (Radix, Base UI) et des générateurs OpenAPI et GraphQL. Prend en charge Next.js, Astro, Tanstack Start, Waku et React Router.

## Comment c'est branché
```mermaid
flowchart TD
  D["apps/docs"] --> R["packages/radix-ui"]
  R --> C["packages/core"]
  B["packages/base-ui"] --> C
  O["packages/openapi"] --> C
  G["packages/graphql"] --> C
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Tous les paquets sont en ESM uniquement.

## Ce que ce n'est pas
Pas un générateur autonome pour un projet Python : il faut une application React. Le README ne détaille pas les fonctions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pertinent pour documenter une API via OpenAPI si la pile est déjà React ; sinon le coût d'entrée est trop élevé.

