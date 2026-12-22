---
schema: 1
depot: NVIDIA/cuda-samples
source_readme_sha: 96850507b9494e43
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# NVIDIA/cuda-samples

> **Exemples officiels** illustrant les fonctions du CUDA Toolkit, pour les développeurs GPU.

## Le problème
La documentation CUDA seule ne montre pas comment assembler noyaux, mémoire et bibliothèques.
Sans exemples exécutables, chaque fonction se découvre à tâtons.

## Ce que ça fait vraiment
Exemples C++ classés de l'introduction aux bibliothèques, performances, libNVVM et CUDA Tile.
Exemples Python centrés sur cuda.core, avec interopérabilité PyTorch et TensorFlow.
Construction par CMake pour Linux, Windows, Tegra et QNX.
Cible CUDA Toolkit 13.4.

## Comment c'est branché
```mermaid
flowchart TD
  BS["CMake Build System"] --> CPP["cpp : 0 à 9"]
  TC["cmake/toolchains"] --> PF["8_Platform_Specific"]
  BS --> OUT["build/bin"]
  PY["python"] --> CC["cuda.core"]
  CPP --> DEP["Dépendances tierces"]
  RT["run_tests.py"] --> OUT
```

## Essayer
```bash
git clone https://github.com/NVIDIA/cuda-samples.git
cd cuda-samples
mkdir build && cd build
cmake ..
make -j$(nproc)
```

## Coût et pièges
GPU NVIDIA et CUDA Toolkit obligatoires, CMake 3.20 ou plus ; la compilation pour toutes les architectures est longue.
Certains exemples exigent FreeImage, Vulkan, MPI ou d'autres dépendances.

## Ce que ce n'est pas
Ni une suite de validation CUDA ni un banc de performance, dit le README.
Les exemples Python ne sont pas construits par CMake.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller comme référence à ouvrir quand tu écris un noyau ou un interop PyTorch, rien à adopter en tant qu'outil.

