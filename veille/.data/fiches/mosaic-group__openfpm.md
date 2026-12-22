---
schema: 1
depot: mosaic-group/openfpm
source_readme_sha: f7b69235a6dd327b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# mosaic-group/openfpm

> **Bibliothèque C++ de simulations particulaires parallèles sur CPU et GPU, pour chercheurs.**

## Le problème
Écrire un code de particules distribué demande de gérer communications, voisinages et maillages.
C'est long à refaire pour chaque modèle.

## Ce que ça fait vraiment
Structures distribuées, listes de cellules et de Verlet, grilles creuses.
Opérateurs DC-PSE et SPH, interpolations particules-maillage.
Backends CUDA, HIP, OpenMP et alpaka ; liens avec PETSc et Eigen.

## Comment c'est branché
```mermaid
flowchart TD
  SCR["script"] --> CM["CMakeLists.txt"]
  MOD["cmake_modules"] --> CM
  CM --> VEC["example/Vector"]
  CM --> GRID["example/Grid"]
  CM --> SP["example/SparseGrid"]
  VC["example/VCluster"] --> VEC
  GRID --> NUM["example/Numerics"]
```

## Essayer
Aucune commande documentée dans le README ; la compilation est décrite sur le site du projet.

## Coût et pièges
Compilation C++ avec dépendances lourdes ; GPU utile mais non obligatoire. macOS, Linux et WSL.

## Ce que ce n'est pas
Ce n'est pas un solveur clé en main.
Il faut écrire sa simulation en C++.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf calcul scientifique : sans rapport direct avec l'apprentissage automatique ou le MLOps.

