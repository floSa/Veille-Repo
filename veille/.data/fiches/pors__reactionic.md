---
schema: 1
depot: pors/reactionic
source_readme_sha: df3099eefa95e69b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# pors/reactionic

> **Composants Ionic** portés en React pour construire des applications mobiles hybrides en JavaScript.

## Le problème
Ionic v1 reposait sur Angular. Les développeurs React ne pouvaient pas utiliser ses composants directement.

## Ce que ça fait vraiment
Fournit des composants React reprenant ceux d'Ionic : navigation, listes, modales, onglets, menus latéraux.
S'appuie sur les feuilles SCSS et les icônes d'Ionic.
Une démo « kitchen sink » sert de point de départ. La prise en charge d'Ionic v2 était annoncée sans date.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/index.js"] --> NAV["ionNavView.js"]
  IDX --> LST["ionList.js"]
  IDX --> MOD["ionModal.js"]
  MOD --> ANI["animate.js"]
  NAV --> CON["containers.js"]
  LST --> KEY["keyboard.js"]
  SC["_ionic.scss"] --> RS["_reactionic.scss"]
```

## Essayer
```bash
npm install reactionic --save
```

## Coût et pièges
Gratuit. Dernier push en 2019 et licence non identifiée par GitHub. Les dépendances sont probablement périmées face aux React actuels.

## Ce que ce n'est pas
Pas React Native : c'est de l'hybride web. Pas compatible avec Ionic v2 ou ultérieur. Ne dépend pas de Meteor, bien qu'inspiré de Meteoric.

## Alternatives
Aucun dépôt nommé clairement dans le README, hors Meteoric cité comme modèle.

## Pour toi
Ignorer : projet à l'arrêt depuis des années et lié à une version d'Ionic dépassée.

