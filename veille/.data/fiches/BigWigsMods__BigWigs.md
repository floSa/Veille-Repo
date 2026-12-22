---
schema: 1
depot: BigWigsMods/BigWigs
source_readme_sha: 1a211901c67b1d8c
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# BigWigsMods/BigWigs

> **Extension World of Warcraft annonçant les mécaniques de boss aux joueurs de raid.**

## Le problème
En raid, les mécaniques s'enchaînent trop vite pour être suivies sans alertes.

## Ce que ça fait vraiment
Un module par rencontre déclenche messages, barres de temps et sons.
Des plugins gèrent l'affichage, des options la configuration et onze langues la traduction.

## Comment c'est branché
```mermaid
flowchart TD
  TC["BigWigs.toc"] --> LD["Loader.lua"]
  LD --> CR["Core/Core.lua"]
  CR --> BP["BossPrototype.lua"]
  CR --> PP["PluginPrototype.lua"]
  BP --> RD["modules de boss"]
  PP --> PL["Bars Messages Sound"]
```

## Essayer
Aucune commande documentée. Installation par les liens de téléchargement du README.

## Coût et pièges
Nécessite le jeu World of Warcraft.
Les donjons à cinq demandent LittleWigs en plus.

## Ce que ce n'est pas
Ne couvre ni les minuteurs de champs de bataille ni la gestion de raid.
Aucune licence déclarée.

## Alternatives
- LittleWigs : complément pour le contenu à cinq et en solo.
- Capping : minuteurs de champs de bataille.
- oRA3 : gestion de raid.

## Pour toi
À ignorer : extension de jeu en Lua sans usage professionnel pour la donnée.

