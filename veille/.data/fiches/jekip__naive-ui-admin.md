---
schema: 1
depot: jekip/naive-ui-admin
source_readme_sha: 700429e4642a442a
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jekip/naive-ui-admin

> **Modèle d'interface d'administration** en Vue 3, Naive UI et TypeScript, pour développeurs front.

## Le problème
Chaque back-office réécrit menus, permissions, tableaux et formulaires.

## Ce que ça fait vraiment
Fournit composants Table et Form enveloppés, menus dynamiques, permissions au bouton près, thèmes et bilinguisme chinois/anglais.
Données simulées par un mock, désactivable pour brancher un backend.
Budget de taille vérifié en CI.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.ts"] --> R["router/index.ts"]
  R --> G["guards.ts"]
  G --> U["store/modules/user.ts"]
  M --> V["src/views/"]
  V --> A["src/api/"]
  A --> H["utils/http/alova"]
  H --> K["mock/"]
```

## Essayer
```bash
git clone https://github.com/jekip/naive-ui-admin.git
cd naive-ui-admin
pnpm install
pnpm run dev
```

## Coût et pièges
MIT, utilisable commercialement ; Node 20.19 et pnpm 10. Les éditions commerciales, fermées, sont vendues à part.

## Ce que ce n'est pas
Pas de backend : les données sont simulées.
Les pages métier ne sont pas traduites ; la version 3 contient des ruptures.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer sauf si tu dois monter un back-office Vue ; pour une démo data, un outil Python ira plus vite.

