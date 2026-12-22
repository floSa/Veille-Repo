---
schema: 1
depot: shadps4-emu/shadPS4
source_readme_sha: 6b1150aeb8744fba
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# shadps4-emu/shadPS4

> **Émulateur** PlayStation 4 en C++ pour Windows, Linux et macOS, encore jeune.

## Le problème
Les jeux PS4 ne tournent que sur la console.
Les lancer sur PC demande de réimplémenter les bibliothèques système et le rendu graphique.

## Ce que ça fait vraiment
Le dépôt contient le cœur de l'émulateur, sans interface graphique : celle-ci est dans QtLauncher.
Il charge un jeu, émule les bibliothèques PS4, recompile les shaders et rend via Vulkan.
Des touches clavier, souris et manettes sont prises en charge, avec des réglages par jeu.
Certains modules firmware doivent être extraits de ta propre console.

## Comment c'est branché
```mermaid
flowchart TD
  L["Loader"] --> M["Memory Management"]
  C["CPU Emulation"] --> M
  C --> B["Library Implementation"]
  C --> V["Video Core"]
  V --> S["Shader Recompiler"]
  S --> R["Vulkan Renderer"]
  I["Input Handling"] --> C
```

## Essayer
```bash
shadPS4 CUSA00001
shadPS4 --fullscreen true --config-clean CUSA00001
shadPS4 /path/to/game.elf
```

## Coût et pièges
Modules firmware et jeux à extraire d'une console que tu possèdes. GPU compatible Vulkan à prévoir.
Sur macOS, version 26.0 minimum ; les Mac Intel ne sont pas pris en charge.

## Ce que ce n'est pas
Pas une expérience sans défaut : le projet se dit à un stade précoce.
Pas une application avec interface : il faut QtLauncher pour l'usage courant.

## Alternatives
- QtLauncher (projet compagnon) : la voie conseillée à l'utilisateur final.

## Pour toi
Sans rapport avec la data ou le MLOps ; intéressant seulement si tu veux étudier un recompilateur de shaders en C++.

