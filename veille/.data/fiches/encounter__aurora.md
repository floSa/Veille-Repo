---
schema: 1
depot: encounter/aurora
source_readme_sha: f1ed2160c299f653
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# encounter/aurora

> Couche de compatibilité GameCube et Wii pour porter des jeux décompilés sur plateformes modernes.

## Le problème
Le code décompilé appelle des API Dolphin absentes des PC et mobiles. Il faut réécrire graphismes, manettes, disques et sauvegardes.

## Ce que ça fait vraiment
Réimplémente GX, PAD, DVD et CARD au-dessus de SDL3 et de WebGPU (Dawn), pour D3D12, Vulkan et Metal.
Gère cache de pipelines, textures au format Dolphin, écran large et sauvegardes `.gci` et `.raw`.
Alimente des portages terminés, dont Dusklight.

## Comment c'est branché
```mermaid
flowchart TD
  DH["include/dolphin/gx.h"] --> GX["lib/dolphin/gx/GXManage.cpp"]
  GX --> GXC["lib/gx/command_processor.cpp"]
  GXC --> PC["lib/gfx/pipeline_cache.cpp"]
  PC --> RW["lib/gfx/render_worker.cpp"]
  RW --> WG["lib/webgpu/gpu.cpp"]
  DH --> PAD["lib/dolphin/pad/pad.cpp"]
  DH --> DVD["lib/dolphin/dvd/dvd.cpp"]
```

## Essayer
Aucune commande dans le README : la compilation est décrite dans `docs/building.md` (CMake).

## Coût et pièges
Toolchain C++ et CMake, plus les données du jeu d'origine à fournir par tes soins pour un portage.

## Ce que ce n'est pas
Ce n'est pas un émulateur : il faut un code source décompilé à recompiler avec la bibliothèque.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : travail de rétro-portage de jeux, sans usage en data, IA ou MLOps.

