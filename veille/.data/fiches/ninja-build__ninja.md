---
schema: 1
depot: ninja-build/ninja
source_readme_sha: fbd92186f97112c6
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ninja-build/ninja

> **Petit système de build rapide, habituellement piloté par un générateur comme CMake.**

## Le problème
Les builds incrémentaux de gros projets perdent du temps à déterminer quoi recompiler.

## Ce que ça fait vraiment
Lit `build.ninja`, construit le graphe de dépendances, lance les commandes en parallèle et journalise les résultats. Un seul binaire suffit, sans installation.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/ninja.cc"] --> MP["manifest_parser.cc"]
  LEX["lexer.cc"] --> MP
  MP --> ST["state.cc"]
  ST --> GR["graph.cc"]
  GR --> BD["build.cc"]
  BD --> SP["subprocess-posix.cc"]
  BD --> BL["build_log.cc"]
```

## Essayer
```bash
cmake -Bbuild-cmake -DBUILD_TESTING=OFF
cmake --build build-cmake
```

## Coût et pièges
Gratuit. La compilation passe par Python ou CMake ; des binaires Linux, Mac et Windows existent.

## Ce que ce n'est pas
Pas un générateur de configuration ni un gestionnaire de paquets. Pas une bibliothèque : aucune API publique.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile dès qu'on compile des extensions C++ ou CUDA : il raccourcit les reconstructions sans effort.

