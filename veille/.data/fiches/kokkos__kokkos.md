---
schema: 1
depot: kokkos/kokkos
source_readme_sha: 4a27b6e0e9836c5a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# kokkos/kokkos

> **Bibliothèque C++** pour écrire un code parallèle unique, exécutable sur CPU et GPU de supercalculateurs.

## Le problème
Maintenir une version du même noyau de calcul par matériel (CUDA, HIP, SYCL, OpenMP) coûte très cher.

## Ce que ça fait vraiment
Abstrait l'exécution parallèle et le placement mémoire sur plusieurs niveaux.
Moteurs : CUDA, HIP, SYCL, HPX, OpenMP et threads C++.
Modules complémentaires d'algorithmes, de conteneurs et de SIMD.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> CORE["core/src"]
  DE["tpls/desul"] --> CORE
  MD["tpls/mdspan"] --> CORE
  CORE --> AL["algorithms/src"]
  CORE --> CT["containers/src"]
  CORE --> SI["simd/src"]
  CORE --> UT["core/unit_test"]
```

## Essayer
```bash
git clone --depth=2 --branch 5.1.0 https://github.com/kokkos/kokkos.git
spack install kokkos
```

## Coût et pièges
Compilateur C++20 requis, et GPU pour exploiter les moteurs accélérés. Licence non identifiée par le catalogue.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque d'apprentissage automatique ni une interface Python.
Il faut réécrire les noyaux avec ses abstractions.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu écris des noyaux GPU portables en C++ ; en Python pur, tu n'en as pas l'usage.

