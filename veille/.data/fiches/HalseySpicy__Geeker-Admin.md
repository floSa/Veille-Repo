---
schema: 1
depot: HalseySpicy/Geeker-Admin
source_readme_sha: 4529aaab67f26a8d
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# HalseySpicy/Geeker-Admin

> **Gabarit d'interface d'administration en Vue 3, TypeScript, Vite et Element Plus.**

## Le problème
Chaque back-office redemande tables, routes dynamiques et permissions.

## Ce que ça fait vraiment
Fournit un composant ProTable configurable par colonnes, des routes dynamiques, des permissions au niveau des boutons, des thèmes, l'i18n et un Axios encapsulé. Le backend est entièrement simulé.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.ts"] --> router["routers/index.ts"]
  router --> dyn["dynamicRouter.ts"]
  dyn --> store["auth.ts"]
  main --> app["App.vue"]
  app --> layout["layouts"]
  layout --> views["views"]
  views --> pro["ProTable"]
  views --> api["api/index.ts"]
```

## Essayer
```bash
git clone https://github.com/HalseySpicy/Geeker-Admin.git
pnpm install
pnpm dev
```

## Coût et pièges
Gratuit, MIT. Le backend mocké est à remplacer. La version React est payante. Documentation en chinois.

## Ce que ce n'est pas
Pas une application complète : ni serveur ni base de données.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf back-office Vue à monter ; pour un tableau de bord data, un outil en Python sera plus direct.

