---
schema: 1
depot: Bannerlord-Coop-Team/BannerlordCoop
source_readme_sha: 3c1b07b9256dd6e2
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# Bannerlord-Coop-Team/BannerlordCoop

> **Mod coopératif** pour jouer à plusieurs la campagne de Mount & Blade II: Bannerlord.

## Le problème
La campagne du jeu est solo : impossible d'y construire un royaume ou de combattre avec des amis.

## Ce que ça fait vraiment
Il partage une campagne persistante entre joueurs, chacun avec son personnage et ses troupes, avec batailles et sièges. Un serveur dédié est inclus et recommandé. Il est optimisé pour huit joueurs.

## Comment c'est branché
```mermaid
flowchart TD
  core["Coop.Core"] --> gi["GameInterface"]
  core --> miss["Missions"]
  core --> deploy["deploy/SubModule.xml"]
  e2e["E2E.Tests"] --> core
  deploy --> work["Workshop/publish.bat"]
```

## Essayer
Aucune commande : s'abonner sur le Steam Workshop puis activer le module Coop dans le lanceur.

## Coût et pièges
Le jeu est nécessaire, dans la version 1.4.8 prise en charge, sans autres mods ni DLC War Sails.

## Ce que ce n'est pas
Ce n'est pas un mode officiel du jeu, et la compatibilité avec d'autres mods n'est pas garantie.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : mod de jeu en C#, sans application à la data ou à l'IA.

