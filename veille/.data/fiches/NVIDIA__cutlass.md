---
schema: 1
depot: NVIDIA/cutlass
source_readme_sha: 4c8b2f037b278ef2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# NVIDIA/cutlass

> **Abstractions CUDA et Python pour écrire des multiplications de matrices**, destinées aux développeurs de noyaux GPU.

## Le problème
Écrire un GEMM performant à la main oblige à gérer tuilage, mouvements de données et instructions propres à chaque architecture.

## Ce que ça fait vraiment
Bibliothèque C++ à en-têtes seuls : GEMM, convolution implicite et épilogues, sur CuTe qui décrit la disposition des tenseurs et des threads.
CuTe DSL, en bêta publique, écrit ces noyaux en Python avec une compilation plus rapide.
La version 4.8 ajoute un début de prise en charge de Rubin.

## Comment c'est branché
```mermaid
flowchart TD
  CUTE["include/cute"] --> CORE["include/cutlass"]
  BS["CMake"] --> CORE
  CORE --> EX["examples"]
  CORE --> PY["python"]
  CORE --> PROF["tools/profiler"]
  CORE --> TESTS["test"]
```

## Essayer
```bash
export CUDACXX=${CUDA_INSTALL_PATH}/bin/nvcc
mkdir build && cd build
cmake .. -DCUTLASS_NVCC_ARCHS=80
make test_unit -j
```

## Coût et pièges
GPU NVIDIA (Volta ou plus), CUDA 11.4 minimum, C++17. Les builds CUTLASS 3.x sont signalés cassés sous Windows.
La 4.8 liste des instructions compactées qui produisent des résultats faux sur certaines cibles : lire les problèmes connus.

## Ce que ce n'est pas
Ce n'est pas un moteur d'inférence : on écrit ses noyaux.
Les noyaux compilés pour `sm100a` ne tournent pas sur les RTX 50.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : essentiel si tu écris des noyaux d'attention ou de GEMM sur mesure, inutile si PyTorch te suffit.

