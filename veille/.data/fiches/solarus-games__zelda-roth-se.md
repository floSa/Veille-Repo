---
schema: 1
depot: solarus-games/zelda-roth-se
source_readme_sha: 48de73d8515943ad
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, archivé, dernier commit ancien]
verdict: ignorer
---

# solarus-games/zelda-roth-se

> **Remake d'un fangame Zelda** avec le moteur Solarus, pour joueurs et créateurs de jeux.

## Le problème
Le jeu original en C++ de 2006 reposait sur un code propre à lui.
Les créateurs sous Solarus manquent d'exemples complets de scripts.

## Ce que ça fait vraiment
Rejoue l'aventure sur Solarus, en français et en anglais.
Scripte toutes les armes : marteau, grappin, arc, bâtons de feu et de glace.
Gère des salles de donjon avec restauration des ennemis et des pots.

## Comment c'est branché
```mermaid
flowchart TD
  M1["data/main.lua"] --> J1["data/maps"]
  J1 --> J2["data/enemies"]
  J1 --> J3["data/items"]
  J2 --> R1["data/sprites"]
  J1 --> R2["data/sounds"]
  K1["CMakeLists.txt"] --> K2["make_quest_package"]
```

## Essayer
Aucune commande documentée dans le README : il faut Solarus pour jouer.

## Coût et pièges
Dépôt archivé, dernier push en 2018. Aucune licence déclarée, et l'univers Zelda appartient à un tiers.

## Ce que ce n'est pas
Ce n'est pas un jeu officiel.
Ce n'est pas un projet maintenu ni le moteur Solarus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : jeu archivé en Lua, sans rapport avec la data ou l'IA.

