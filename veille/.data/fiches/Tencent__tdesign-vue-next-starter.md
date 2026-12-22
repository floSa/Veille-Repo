---
schema: 1
depot: Tencent/tdesign-vue-next-starter
source_readme_sha: d667818ef8aeac84
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Tencent/tdesign-vue-next-starter

> **Gabarit** d'interface d'administration Vue 3 avec TDesign, pour les équipes front-end.

## Le problème
Monter un back-office oblige à recâbler routage, état, thème et pages types à chaque projet.
Ce socle les fournit déjà assemblés.

## Ce que ça fait vraiment
Projet Vue 3, Vite, Pinia et TypeScript avec pages prêtes : tableau de bord, formulaires, listes, connexion.
`permission.ts` filtre les routes selon le store, les appels passent par un client Axios.
Les données sont simulées par mock en développement ; thème et mode sombre configurables.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> ROUT["src/router/index.ts"]
  PERM["src/permission.ts"] --> ROUT
  PERM --> STORE["src/store/modules"]
  ROUT --> PAGES["src/pages"]
  PAGES --> API["src/api"]
  API --> REQ["src/utils/request"]
  REQ --> MOCK["mock/index.ts"]
```

## Essayer
```bash
npm i tdesign-starter-cli@latest -g
td-starter init
npm install
npm run dev
```

## Coût et pièges
Gratuit, Node requis. Les données affichées sont fictives : il faut brancher sa propre API à la place du mock.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de composants : celle-ci est TDesign, dont le dépôt est un usage type.
Aucun serveur ni authentification réelle ne sont fournis.

## Alternatives
Non documenté dans le README.

## Pour toi
À ignorer sauf besoin d'un back-office Vue : pour exposer un modèle, ce gabarit demande un travail front-end hors de ton métier.

