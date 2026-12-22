---
schema: 1
depot: eden-emulator/mirror
source_readme_sha: 1efe39ec9526ca7f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# eden-emulator/mirror

> **Miroir d'Eden**, émulateur Switch libre en C++ dérivé de yuzu, pour PC et Android.

## Le problème
Après la disparition de yuzu, il faut un émulateur Switch maintenu.

## Ce que ça fait vraiment
Émule le système, recompile le CPU avec dynarmic et gère le GPU, avec interfaces Qt et Android.
Le README affirme faire tourner la plupart des jeux commerciaux à pleine vitesse sur un matériel suffisant.

## Comment c'est branché
```mermaid
flowchart TD
  yuzu["src/yuzu"] --> core["src/core"]
  andr["src/android"] --> core
  core --> dyn["src/dynarmic"]
  core --> vid["src/video_core"]
  cm["CMakeLists.txt"] --> core
  cpm["cpmfile.json"] --> ext["externals"]
```

## Essayer
Aucune commande dans le README ; voir le guide de build ou la page des releases.

## Coût et pièges
Gratuit ; matériel assez puissant requis. Les jeux et fichiers système sont à fournir, dans le respect du droit.

## Ce que ce n'est pas
Pas le dépôt principal : c'est un miroir.
Pas de liste de compatibilité publiée.

## Alternatives
- yuzu : le projet dont Eden est dérivé.

## Pour toi
Ignorer : émulation de jeux, sans intérêt pour la data ou l'IA.

