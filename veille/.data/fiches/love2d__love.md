---
schema: 1
depot: love2d/love
source_readme_sha: 28b65544b4e889a7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# love2d/love

> **Cadre de jeux 2D en Lua, multiplateforme, pour développeurs indépendants.**

## Le problème
Écrire un jeu 2D portable demande de gérer graphisme, son et plateformes à la main.
Les moteurs complets sont lourds pour un petit projet.

## Ce que ça fait vraiment
Exécute des projets Lua avec modules graphiques, audio et autres, sur Windows, macOS, Linux, Android et iOS.
Rendu OpenGL, Vulkan ou Metal via SDL3.
Suite de tests couvrant les API, lancée comme un jeu ordinaire.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> MAIN["src/love.cpp"]
  MAIN --> MOD["src/modules"]
  MOD --> COM["src/common"]
  MOD --> LIB["src/libraries"]
  MAIN --> SCR["src/scripts"]
  TEST["testing/main.lua"] --> MOD
```

## Essayer
```bash
cmake -B build -S. --install-prefix $PWD/prefix
cmake --build build --target install -j$(nproc)
love testing
```

## Coût et pièges
La branche `main` prépare la prochaine version majeure et n'est pas stable.
Les contributions produites avec une IA générative sont refusées.

## Ce que ce n'est pas
Pas un moteur avec éditeur visuel ni 3D.
La documentation est sur un wiki externe.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : développement de jeux en Lua, loin de la data et du MLOps.

