---
schema: 1
depot: BeamMP/BeamMP
source_readme_sha: d3361a3a75201d06
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# BeamMP/BeamMP

> **Mod Lua ajoutant le multijoueur en ligne au jeu BeamNG.drive.**

## Le problème
Le mod répond à l'envie de jouer à plusieurs à BeamNG.drive.
Il synchronise véhicules et discussion entre joueurs.

## Ce que ça fait vraiment
Un lanceur séparé démarre le jeu, se connecte à un serveur et relaie positions, rotations et messages au mod Lua.
Le mod synchronise l'état des véhicules et affiche discussion et liste des joueurs.
Lanceur et serveur, en C++, sont dans des dépôts distincts.

## Comment c'est branché
```mermaid
flowchart TD
  NET["MPCoreNetwork.lua"] --> GNET["MPGameNetwork.lua"]
  GNET --> VGE["MPVehicleGE.lua"]
  VGE --> VVE["MPVehicleVE.lua"]
  VVE --> POS["positionVE.lua et velocityVE.lua"]
  VVE --> SYNC["syncedControllers"]
  LOC["locales/translations"] --> UI["ui-vue/mods/BeamMP"]
```

## Essayer
Aucune commande documentée : télécharger l'installateur sur BeamMP.com, lancer le jeu, choisir un serveur.

## Coût et pièges
Il faut posséder BeamNG.drive ; compte invité ou forum BeamMP.
Le serveur est annoncé gratuit pour un usage non commercial.

## Ce que ce n'est pas
Pas un jeu autonome.
Ce dépôt ne contient ni le lanceur ni le serveur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : mod de jeu vidéo, sans usage data ou IA.

