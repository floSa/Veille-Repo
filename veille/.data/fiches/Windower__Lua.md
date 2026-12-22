---
schema: 1
depot: Windower/Lua
source_readme_sha: d755258b3e464019
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# Windower/Lua

> **Addons Lua officiels** de Windower v4, pour les joueurs de Final Fantasy XI.

## Le problème
Le jeu n'offre pas nativement certaines aides d'équipement, de combat ou d'inventaire.

## Ce que ça fait vraiment
Rassemble les addons officiels, chacun dans son dossier sous `addons/`.
Des bibliothèques communes lisent les paquets, les ressources, la configuration et l'affichage.
On y trouve GearSwap, battlemod, scoreboard et organizer.

## Comment c'est branché
```mermaid
flowchart TD
  A["definitions/libs.lua"] --> B["addons/libs/packets.lua"]
  B --> C["addons/GearSwap"]
  B --> D["addons/battlemod"]
  E["addons/libs/config.lua"] --> F["addons/scoreboard"]
  G["addons/addons.xml"] --> C
```

## Essayer
Aucune commande documentée. Le guide d'écriture d'addons est sur dev.windower.net.

## Coût et pièges
Les addons tournent dans Windower v4 avec le jeu, qui a son propre coût non traité ici.
Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas Windower lui-même, ni un projet hors de ce jeu.
La documentation est ailleurs, sur le wiki de développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors champ data et IA, à ignorer car ce sont des scripts propres à un jeu.

