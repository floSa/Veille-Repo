---
schema: 1
depot: MinecraftForge/MinecraftForge
source_readme_sha: 273a75dbff5f33b4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# MinecraftForge/MinecraftForge

> **API et chargeur de mods pour Minecraft, destinés aux joueurs et aux créateurs de mods.**

## Le problème
Minecraft n'offre pas seul une API stable pour charger et faire cohabiter des mods.

## Ce que ça fait vraiment
Applique des correctifs au jeu et compile l'API de modding.
Au lancement, le chargeur découvre les mods via des modules de langage.
Fournit un modèle de projet pour les créateurs et un installateur pour les joueurs.

## Comment c'est branché
```mermaid
flowchart TD
  BL["build-logic"] --> PATCH["patches/minecraft"]
  PATCH --> SRC["src/main"]
  LOADER["fmlloader"] --> CORE["fmlcore"]
  CORE --> LANG["javafmllanguage"]
  LANG --> SRC
  BL --> MDK["forge-mdk"]
```

## Essayer
Aucune commande documentée dans le README : l'installateur se télécharge depuis le site de Forge.

## Coût et pièges
Gratuit ; licence à vérifier dans le dépôt.
Il faut la version de Java exigée par la version de Minecraft (8 à 25).

## Ce que ce n'est pas
Pas un mod en soi ni le jeu : il faut posséder Minecraft.
Les versions « Latest » peuvent être plus instables que les « Recommended ».

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : modding de jeu en Java, sans rapport avec la data ou l'IA.

