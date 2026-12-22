---
schema: 1
depot: qbcore-framework/qb-core
source_readme_sha: e0637f2ca8a1b3fb
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# qbcore-framework/qb-core

> **Noyau de framework** de jeu de rôle pour serveurs FiveM.

## Le problème
Un serveur de jeu de rôle doit gérer joueurs, métiers, objets et véhicules, sinon chaque équipe réécrit ces bases.

## Ce que ça fait vraiment
D'après le code : le serveur gère joueurs, commandes et base SQL, le client gère événements, boucles et interface HTML, le dossier partagé fournit objets, métiers, véhicules et armes. Le README ne contient qu'un renvoi à la documentation.

## Comment c'est branché
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> SP["server/player.lua"]
  FX --> CE["client/events.lua"]
  FX --> SM["shared/main.lua"]
  CE --> SE["server/events.lua"]
  SE --> SP
  SP --> SQ["qbcore.sql"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, GPL-3.0. Requiert un serveur FiveM et une base SQL.

## Ce que ce n'est pas
Ce n'est pas un jeu complet ni un serveur clé en main. L'installation n'est pas décrite dans le README.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : script de serveur de jeu en Lua, sans rapport avec la data ou le ML.

