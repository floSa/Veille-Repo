---
schema: 1
depot: UZDoom/UZDoom
source_readme_sha: fca5726eae7e7b55
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# UZDoom/UZDoom

> Portage moderne de DOOM, continuation de ZDoom et GZDoom, pour joueurs et moddeurs.

## Le problème
Le moteur d'origine ne convient plus aux machines actuelles ni aux mods avancés.

## Ce que ça fait vraiment
Ajoute haute résolution, lumières dynamiques, étages en 3D et modding étendu.
Rendu OpenGL ou Vulkan.
Compilé avec CMake pour Linux, Windows et macOS.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> C["src/common"]
  CM --> ZM["ZMusic"]
  P["src/playsim"] --> GD["src/gamedata"]
  P --> R["src/rendering"]
  R --> ZV["ZVulkan"]
  GD --> W["wadsrc"]
```

## Essayer
Aucune commande documentée ; instructions de compilation dans le wiki du dépôt.

## Coût et pièges
Gratuit, GPLv3 ou ultérieure selon le README. Les données de jeu DOOM sont à fournir (non précisé ici).

## Ce que ce n'est pas
Pas le jeu lui-même : un moteur.

## Alternatives
- GZDoom : projet dont UZDoom est la continuation.
- ZDoom : moteur d'origine.

## Pour toi
À ignorer : moteur de jeu, hors périmètre.

