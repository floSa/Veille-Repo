---
schema: 1
depot: dromara/go-view
source_readme_sha: 7ee66d2cbf78df13
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# dromara/go-view

> **Éditeur** low-code de tableaux de bord grand écran en Vue 3, documentation en chinois.

## Le problème
Composer des écrans de visualisation à la main avec une bibliothèque de graphiques est long.

## Ce que ça fait vraiment
Assemble graphiques ECharts et VChart, textes, images, listes et décorations par glisser.
Branches `master` (front seul) et `master-fetch` (avec requêtes au backend).
Configuration de requêtes, filtres de données et événements.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> APP["src/App.vue"]
  APP --> VIEWS["src/views"]
  VIEWS --> PKG["src/packages"]
  VIEWS --> STORE["src/store"]
  SET["src/settings"] --> VIEWS
  PKG --> STORE
```

## Essayer
```shell
pnpm install
pnpm dev
pnpm run build
```

## Coût et pièges
Gratuit, Node 16.14 recommandé. Le backend est un projet séparé sur Gitee, où paraît aussi le code le plus récent.

## Ce que ce n'est pas
Pas un outil de BI connecté à tes entrepôts par défaut.
Seuls Chrome et Edge sont testés.

## Alternatives
Non documenté dans le README.

## Pour toi
À surveiller si tu dois afficher des indicateurs sur grand écran, la documentation chinoise restant un frein.

