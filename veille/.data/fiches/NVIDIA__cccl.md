---
schema: 1
depot: NVIDIA/cccl
source_readme_sha: ae52e7e9bf5c7a6b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# NVIDIA/cccl

> **Bibliothèques C++ CUDA** réunissant Thrust, CUB et libcudacxx, pour développeurs de noyaux GPU.

## Le problème
Écrire à la main réductions, tris et atomiques sur GPU est difficile et source de bugs.

## Ce que ça fait vraiment
Thrust offre des algorithmes parallèles de haut niveau, CUB des primitives bas niveau, libcudacxx la bibliothèque standard pour hôte et GPU.
Tout est en en-têtes, inclus aussi dans le CUDA Toolkit.
Des liaisons Python existent d'après l'architecture.

## Comment c'est branché
```mermaid
flowchart TD
  A["Application"] --> T["thrust"]
  A --> C["cub"]
  A --> L["libcudacxx"]
  P["python"] --> L
  M["CMakeLists.txt"] --> T
  M --> C
```

## Essayer
```bash
conda config --add channels conda-forge
conda install cccl
git clone https://github.com/NVIDIA/cccl.git
nvcc -Icccl/thrust -Icccl/libcudacxx/include -Icccl/cub main.cu -o main
```

## Coût et pièges
GPU NVIDIA et CUDA Toolkit requis ; CCCL n'est jamais compatible avec un toolkit plus récent que lui.
L'ABI de `thrust::` et `cub::` peut casser sans préavis.

## Ce que ce n'est pas
Ce n'est pas un framework de deep learning.
Aucune prise en charge des GPU d'autres fabricants n'est décrite.

## Alternatives
- cuCollections : tables de hachage GPU, complémentaire.
- NVBench : pour le banc de mesure.

## Pour toi
À surveiller : indispensable si tu écris des noyaux CUDA, invisible sinon puisque les frameworks le tirent pour toi.

