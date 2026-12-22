---
schema: 1
depot: allkern/iris
source_readme_sha: dc89964ea89ca728
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# allkern/iris

> **Émulateur PlayStation 2** pour Windows, Linux et macOS, avec débogueur intégré, encore en développement.

## Le problème
Émuler la PS2, ses trois processeurs et ses périphériques, reste complexe, surtout pour l'étudier ou la préserver.

## Ce que ça fait vraiment
Charge des images ISO, BIN/CUE, CHD, CSO ou des ELF, avec rendu Vulkan jusqu'à 16x SSAA, débogueur et remappage de manettes.
Vise aussi la PSX DESR et des bornes d'arcade basées sur la PS2.

## Comment c'est branché
```mermaid
flowchart TD
  MC["main.cpp"] --> FU["frontend/ui"]
  FU --> EE["src/ee"]
  EE --> IOP["src/iop"]
  EE --> IPU["src/ipu"]
  EE --> SD["src/shared"]
  SH["shaders/"] --> FU
```

## Essayer
```bash
git clone https://github.com/allkern/iris --recursive
cd iris
cmake -S . -B build
cmake --build build -j8
```

## Coût et pièges
Gratuit, nécessite CMake et le SDK Vulkan, plus un dump de BIOS PS2. Sous Windows, seul GCC est pris en charge.

## Ce que ce n'est pas
Pas encore un émulateur pour jouer confortablement : la plupart des jeux tournent à très bas framerate faute de JIT.
Pas de BIOS ni de jeux fournis.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : intéressant pour qui étudie l'émulation, rien à réemployer en data ou MLOps.

