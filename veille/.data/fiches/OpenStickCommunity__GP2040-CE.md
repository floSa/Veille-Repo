---
schema: 1
depot: OpenStickCommunity/GP2040-CE
source_readme_sha: a6c8ea1fa1ed6f95
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# OpenStickCommunity/GP2040-CE

> **Firmware de manette** pour cartes RP2040, destiné aux fabricants de contrôleurs de jeu.

## Le problème
Construire un stick arcade multiplateforme demande un firmware à faible latence et configurable.

## Ce que ça fait vraiment
14 modes d'entrée (PC, consoles, Steam Deck), modes SOCD, LED et écran OLED.
Configuration par une interface web embarquée, stockée selon `config.proto` via nanopb.
Latence moyenne mesurée de 0,76 ms en XInput d'après le README.

## Comment c'est branché
```mermaid
flowchart TD
  C["CMakeLists.txt"] --> S["src"]
  S --> D["src/drivers"]
  S --> A["src/addons"]
  P["proto/config.proto"] --> N["lib/nanopb"]
  N --> S
  W["www/src"] --> S
```

## Essayer
Aucune commande documentée dans le README : voir les pages d'installation et de câblage.

## Coût et pièges
Matériel à acheter : carte RP2040, boutons et câblage.
La compatibilité avec certaines consoles se vérifie dans la documentation.

## Ce que ce n'est pas
Ce n'est pas un logiciel de PC : il se flashe sur la carte.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour le travail : projet de matériel de jeu, hors champ data.

