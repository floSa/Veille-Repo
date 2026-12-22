---
schema: 1
depot: sp00nznet/xboxrecomp
source_readme_sha: 1bad30017af25fca
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# sp00nznet/xboxrecomp

> **Boîte à outils qui recompile statiquement des jeux Xbox en code C natif, pour porteurs.**

## Le problème
Faire tourner un jeu Xbox hors console passe d'ordinaire par un émulateur, peu modifiable.

## Ce que ça fait vraiment
Des scripts Python lisent l'exécutable XBE, le désassemblent, identifient les fonctions et traduisent le x86 en C. Le code généré se lie à des bibliothèques de remplacement : noyau, D3D8, son, GPU, manettes. La première exécution plante : l'ajustement est itératif.

## Comment c'est branché
```mermaid
flowchart TD
  DIS["tools/disasm"] --> FID["tools/func_id"]
  FID --> REC["tools/recomp"]
  REC --> TPL["templates/new-game"]
  TPL --> KER["src/kernel"]
  KER --> NV["src/nv2a"]
  D3D["src/d3d"] --> NV
```

## Essayer
```bash
git clone https://github.com/sp00nznet/xboxrecomp.git
cd xboxrecomp
cmake -S . -B build
cmake --build build --config Release
```

## Coût et pièges
Python 3.10+ avec capstone, CMake, MSVC, Clang ou GCC. Il faut posséder le disque du jeu. Des parties issues de xemu sont sous LGPL.

## Ce que ce n'est pas
Ce n'est pas un émulateur ni un portage automatique : le dépôt ne produit que des bibliothèques, et chaque jeu demande du débogage manuel.

## Alternatives
Aucune retenue : le README cite des émulateurs sans les désigner comme dépôts.

## Pour toi
Ignorer, car c'est de la rétro-ingénierie de jeux, instructive mais hors du champ data, IA et MLOps.

