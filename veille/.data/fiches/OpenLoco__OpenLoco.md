---
schema: 1
depot: OpenLoco/OpenLoco
source_readme_sha: e3951c5b862b20b7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: payant
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# OpenLoco/OpenLoco

> **Réimplémentation libre** du jeu de gestion de transport Locomotion, pour joueurs nostalgiques.

## Le problème
L'original, écrit en assembleur x86, est difficile à corriger, à faire évoluer et à porter.

## Ce que ça fait vraiment
Le jeu a été entièrement réécrit en C++ (décembre 2025) et tourne sous Windows, Linux et macOS. Les objectifs suivants sont un multijoueur solide et de plus grandes limites de carte et de véhicules, bridées par l'ancien format de sauvegarde.

## Comment c'est branché
```mermaid
flowchart TD
  A["CMakeLists.txt"] --> B["src/OpenLoco"]
  B --> C["src/Engine"]
  B --> D["src/Platform"]
  C --> E["src/Core"]
  D --> E
  F["data/language"] --> B
  G["vcpkg.json"] --> A
```

## Essayer
Binaires dans les releases GitHub, ou compilation sous Linux et macOS :
```bash
cmake --preset posix
cmake --build --preset posix-release
```

## Coût et pièges
Les fichiers du jeu d'origine sont obligatoires (achat sur Steam ou GOG). Les versions macOS ne sont pas signées et Gatekeeper peut les bloquer.

## Ce que ce n'est pas
Pas un jeu autonome ni libre dans ses ressources. Le multijoueur est un objectif, pas une fonction acquise.

## Alternatives
Aucune alternative directe : OpenTTD et OpenRCT2, cités, concernent d'autres jeux.

## Pour toi
À ignorer : projet de loisir en C++, sans lien avec la data ou l'IA.

