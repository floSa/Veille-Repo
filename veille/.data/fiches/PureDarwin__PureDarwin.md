---
schema: 1
depot: PureDarwin/PureDarwin
source_readme_sha: e7fcbaddb279ddb3
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# PureDarwin/PureDarwin

> **Système d'exploitation bâti sur les sources Darwin d'Apple, pour passionnés de systèmes.**

## Le problème
Les sources Darwin publiées par Apple ne forment pas à elles seules un système amorçable et utilisable.

## Ce que ça fait vraiment
Il vise les PC x86_64 et l'arm64 (QEMU et quelques cartes), avec un bureau Wayland et X11.
Il fournit ses propres AppKit, Foundation et CoreGraphics pour lancer des applications macOS non modifiées.
Des pilotes AMD, Intel et NVIDIA et une couche elftrans pour binaires Linux complètent l'ensemble.
Nix compile tout et assemble les images, sans SDK Apple.

## Comment c'est branché
```mermaid
flowchart TD
  FLK["flake.nix"] --> PKG["nix/pkgs"]
  TOO["tools"] --> KER["src/Kernel"]
  PKG --> TP["src/ThirdParty"]
  KER --> LIB["src/Libraries"]
  LIB --> FRA["src/Frameworks"]
  FRA --> USR["src/Userspace"]
  USR --> IMG["image.nix"]
```

## Essayer
```bash
nix build .#image-minimal
nix run .#vm
```

## Coût et pièges
Il faut un hôte Linux avec Nix et les flakes ; macOS compile des composants mais pas les images.
La prise en charge matérielle reste partielle selon les cartes (pas de sans-fil ni de GPU sur certaines).

## Ce que ce n'est pas
Pas macOS ni un produit Apple. La compilation directe par cmake n'est pas prise en charge, et la puce Apple M1 est encore en cours de portage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller par curiosité technique, car c'est un travail système impressionnant mais sans usage direct en IA ou MLOps.

