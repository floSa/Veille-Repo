---
schema: 1
depot: zeldaret/botw
source_readme_sha: 0307e8e8806718c7
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# zeldaret/botw

> **Décompilation en cours** de Zelda Breath of the Wild (Switch), pour rétro-ingénieurs.

## Le problème
Comprendre et documenter le fonctionnement interne du jeu demande de reconstituer son code.

## Ce que ça fait vraiment
Reconstruit en C++ le code du jeu (version 1.5.0), pour l'étudier, chercher des glitchs et documenter.
Des CSV et des scripts suivent l'avancement.
Aucun asset n'est inclus : on ne peut pas jouer avec.

## Comment c'est branché
```mermaid
flowchart TD
  TC["ToolchainNX64.cmake"] --> C["CMakeLists.txt"]
  C --> G["src/Game"]
  C --> K["src/KingSystem"]
  C --> L["lib/hkStubs"]
  D["uking_functions.csv"] --> P["count_misordered_functions.py"]
```

## Essayer
Aucune commande documentée ; le README renvoie à botw.link.

## Coût et pièges
Gratuit, sans licence déclarée. Toolchain NX64 nécessaire d'après l'architecture.
Statut juridique d'une décompilation à évaluer.

## Ce que ce n'est pas
Pas un portage ni un jeu jouable.
Pas terminé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : projet de rétro-ingénierie de jeu, sans usage data / IA et README très court.

