---
schema: 1
depot: CleverRaven/Cataclysm-DDA
source_readme_sha: 9d11be4ff964c9b8
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# CleverRaven/Cataclysm-DDA

> **Jeu de survie post-apocalyptique au tour par tour, dans un monde généré procéduralement.**

## Le problème
Il s'agit d'un jeu : il répond à l'envie d'une simulation de survie très détaillée.

## Ce que ça fait vraiment
Génère un monde persistant, puis une boucle de tours applique actions, combat, artisanat, véhicules, PNJ et météo. Versions terminal et graphique, mods pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  MM["main_menu.cpp"] --> UI["ui_manager.cpp"]
  UI --> T["do_turn.cpp"]
  T --> MAP["map.cpp"]
  T --> C["melee.cpp"]
  T --> SG["savegame.cpp"]
  MOD["mod_manager.cpp"] --> MAP
```

## Essayer
```bash
sudo apt install cataclysm-dda-curses cataclysm-dda-sdl
```

## Coût et pièges
Gratuit. Le README annonce CC BY-SA 3.0, avec certains fichiers sous d'autres licences.

## Ce que ce n'est pas
Pas un moteur générique ni un environnement de simulation documenté pour des agents. Le tutoriel intégré peut ne pas fonctionner.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Loisir uniquement, sans rapport avec le travail data ou IA.

