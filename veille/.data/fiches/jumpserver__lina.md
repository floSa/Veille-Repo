---
schema: 1
depot: jumpserver/lina
source_readme_sha: 71bded525b9ac3d6
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# jumpserver/lina

> **Interface web Vue** du bastion d'accès JumpServer, pour ses développeurs.

## Le problème
Le bastion JumpServer a besoin d'un frontend pour gérer les accès.

## Ce que ça fait vraiment
Frontend Vue et Element UI : routeur protégé par des guards, vues dans un layout.
Construit avec Vite, servi par nginx sous `/ui/`.
Cible Chrome et Edge 109+, Firefox 115+, Safari 16+.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html"] --> B["src/main.js"]
  B --> C["src/guards.js"]
  C --> D["src/router"]
  D --> E["src/layout"]
  E --> F["src/views"]
  G["vite.config.js"] --> B
  H["Dockerfile et nginx.conf"] --> G
```

## Essayer
```bash
corepack enable
yarn install
yarn serve
yarn build:prod
```

## Coût et pièges
Node 24, yarn 4 et un serveur d'API JumpServer déjà en fonctionnement. README en chinois.

## Ce que ce n'est pas
Ce n'est pas le bastion lui-même, seulement son interface.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu exploites JumpServer et veux adapter son interface.

