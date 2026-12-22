---
schema: 1
depot: facebook/openzl
source_readme_sha: 28c41032ed44fcf4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# facebook/openzl

> **Cadre de compression spécialisée selon le format des données, pour gros volumes structurés.**

## Le problème
Les compresseurs génériques ignorent la structure des données et perdent du ratio.

## Ce que ça fait vraiment
On décrit les données et il construit un compresseur adapté, lisible par un seul décompresseur universel.
Il inclut une bibliothèque C, des liaisons C++ et Python, un CLI et des outils d'entraînement.
Des parseurs prévoient CSV, parquet et gguf.

## Comment c'est branché
```mermaid
flowchart TD
  INC["include/openzl"] --> SRC["src/openzl"]
  SRC --> CPP["cpp"]
  CPP --> PY["py"]
  PARS["custom_parsers"] --> SRC
  SRC --> CLI["cli zli"]
  SRC --> TRAIN["tools/training"]
```

## Essayer
```bash
make
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DOPENZL_BUILD_TESTS=ON ..
make -j
```

## Coût et pièges
Compilateur C11 et C++17 ; MSVC mal pris en charge.
API et format peuvent encore changer : n'utiliser que les versions étiquetées.

## Ce que ce n'est pas
Pas un remplaçant direct de zstd pour tout flux : le gain suppose des données structurées.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À tester sur tes jeux de données volumineux (parquet, poids gguf), car le gain potentiel de stockage est concret.

