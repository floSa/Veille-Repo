---
schema: 1
depot: danmar/cppcheck
source_readme_sha: 2c0b692dffc2c6a3
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# danmar/cppcheck

> **Analyseur statique pour C et C++**, en ligne de commande ou avec interface graphique.

## Le problème
Des bogues C et C++ passent la compilation et n'apparaissent qu'à l'exécution.

## Ce que ça fait vraiment
Analyse le source sans l'exécuter, après prétraitement par simplecpp.
Configurations pour bibliothèques et plateformes cibles, règles regex optionnelles (PCRE).
Addons Python, dont des contrôles MISRA.
Extension VS Code officielle.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cli"] --> LIB["lib"]
  GUI["gui"] --> LIB
  LIB --> PP["externals/simplecpp"]
  CFG["cfg"] --> LIB
  PLAT["platforms"] --> LIB
  LIB --> ADD["addons"]
```

## Essayer
```bash
cmake -S . -B build
cmake --build build
make
```

## Coût et pièges
Gratuit sous GPL-3.0 ; une version premium payante existe. Compilateur C++11, CMake 3.22 pour la voie CMake. Le dépôt a déménagé vers cppcheck-opensource/cppcheck.

## Ce que ce n'est pas
Ce n'est pas un compilateur ni un détecteur dynamique d'erreurs mémoire.
Les paquets des distributions sont souvent en retard de version.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu maintiens des extensions C++ (inférence, liaisons Python) ; sinon inutile.

