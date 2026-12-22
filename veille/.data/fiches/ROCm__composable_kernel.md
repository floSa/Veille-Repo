---
schema: 1
depot: ROCm/composable_kernel
source_readme_sha: a32b4f9c5e8a6c24
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [GPU, Docker, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# ROCm/composable_kernel

> Bibliothèque HIP C++ de noyaux de calcul pour le machine learning sur GPU AMD.

## Le problème
Écrire des noyaux rapides et portables pour les opérateurs d'apprentissage sur plusieurs architectures est très coûteux.

## Ce que ça fait vraiment
Modèle de programmation par tuiles et transformation de coordonnées tensorielles.
Quatre couches, des opérateurs templates jusqu'à une API client.
Fournit un profiler, des exemples, des tests et un usage en bibliothèque précompilée.

## Comment c'est branché
```mermaid
flowchart TD
  CK["include/ck"] --> LIB["library/src"]
  CKT["include/ck_tile"] --> TE["tile_engine/ops"]
  DISP["dispatcher/codegen"] --> TE
  LIB --> CE["client_example"]
  LIB --> PR["profiler/src"]
  LIB --> TS["test"]
```

## Essayer
```bash
DOCKER_BUILDKIT=1 docker build -t ck:latest -f Dockerfile .
cmake -D CMAKE_PREFIX_PATH=/opt/rocm -D CMAKE_CXX_COMPILER=/opt/rocm/bin/hipcc -D CMAKE_BUILD_TYPE=Release -D GPU_TARGETS="gfx908;gfx90a" ..
make -j"$(nproc)"
```

## Coût et pièges
Compilation longue, environ 2 Go de RAM par thread ; le README annonce MIT mais GitHub ne l'identifie pas. Toujours fixer `GPU_TARGETS`.

## Ce que ce n'est pas
Ce n'est pas un framework d'entraînement, et les exemples donnés visent l'écosystème ROCm, pas CUDA.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu déploies sur GPU AMD ou profiles des opérateurs ; sinon tu en profiteras seulement à travers les frameworks.

