---
schema: 1
depot: HansKristian-Work/vkd3d-proton
source_readme_sha: a893d93bab45d8f5
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# HansKristian-Work/vkd3d-proton

> **Implémentation de Direct3D 12 sur Vulkan**, pour faire tourner les jeux Windows sous Proton.

## Le problème
Les jeux Direct3D 12 ne fonctionnent pas nativement sous Linux.

## Ce que ça fait vraiment
Fournit `d3d12.dll` et `d3d12core.dll` de remplacement, utilisables sous Wine ou Proton.
Traduit les shaders DXBC et DXIL vers SPIR-V et les met en cache.
Fork de VKD3D orienté performance et compatibilité des jeux.
Outils de débogage des plantages GPU et des descripteurs inclus.

## Comment c'est branché
```mermaid
flowchart TD
  d3d12["libs/d3d12"] --> core["libs/d3d12core"]
  core --> vkd3d["libs/vkd3d"]
  vkd3d --> shader["libs/vkd3d-shader"]
  vkd3d --> common["libs/vkd3d-common"]
  meson["meson.build"] --> d3d12
  tests["tests"] --> d3d12
```

## Essayer
```bash
git clone --recursive https://github.com/HansKristian-Work/vkd3d-proton
./package-release.sh master /your/target/directory --no-package
```

## Coût et pièges
GPU avec pilote Vulkan 1.3 et extensions précises, de préférence très récent.
La compilation demande Meson, glslang, Mingw-w64 et wine.

## Ce que ce n'est pas
Pas compatible avec l'API autonome du VKD3D d'origine, et sans composants DXGI propres (ceux de DXVK).
Les anciens pilotes ne sont pas une priorité.

## Alternatives
- VKD3D (WineHQ) : le projet d'origine, si la compatibilité de son API autonome compte.

## Pour toi
Ignorer pour un profil data / IA / MLOps : c'est de la couche graphique pour le jeu, sans apport pour le calcul.

