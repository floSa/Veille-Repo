---
schema: 1
depot: xiaoshengxianjun/51mazi
source_readme_sha: 949c3765ef5688b1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# xiaoshengxianjun/51mazi

> **Logiciel de bureau** d'écriture de romans avec outils de construction d'univers et aide IA.

## Le problème
Un romancier disperse manuscrit, fiches de personnages, cartes et chronologie entre plusieurs outils.

## Ce que ça fait vraiment
Éditeur TipTap, gestion multi-livres avec mot de passe, cartes sur canvas, graphes de relations, chronologie, lexique, générateur de noms.
DeepSeek polit et continue le texte ; Tongyi Wanxiang génère couvertures, portraits et scènes. Un module télécharge des romans depuis des sources web.

## Comment c'est branché
```mermaid
flowchart TD
  REND["src/renderer (Vue 3)"] --> PRE["src/preload/index.js"]
  PRE --> MAIN["src/main/index.js"]
  MAIN --> TRASH["src/main/trash.js"]
  EB["electron-builder.yml"] --> UPD["dev-app-update.yml"]
  REL["scripts/release.js"] --> EB
```

## Essayer
```bash
npm install
npm run dev
npm run build:linux
```

## Coût et pièges
Application gratuite ; les fonctions IA exigent tes clés DeepSeek et Tongyi, facturées à l'usage. Interface et documentation surtout en chinois.

## Ce que ce n'est pas
Pas entièrement local : le texte sélectionné part vers les API IA quand on les utilise.
Le téléchargement de romans pose des questions de droits, que le README renvoie à l'utilisateur.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : outil d'auteur, l'intégration IA se limite à des appels d'API sans technique à reprendre.

