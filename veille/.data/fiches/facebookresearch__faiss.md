---
schema: 1
depot: facebookresearch/faiss
source_readme_sha: 24679e12982711be
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: adopter
---

# facebookresearch/faiss

> **Bibliothèque de recherche** de similarité et de clustering sur vecteurs denses, jusqu'à des milliards.

## Le problème
Comparer une requête à des millions de vecteurs de façon exhaustive devient trop lent et trop gourmand en mémoire.

## Ce que ça fait vraiment
Des index exacts ou approchés, avec distance L2, produit scalaire ou cosinus.
Des codes compacts ou binaires et des structures HNSW et NSG.
Un cœur C++ avec liaisons Python/numpy et une API C.
Un GPU optionnel (CUDA, ROCm, cuVS), utilisable en remplacement des index CPU.

## Comment c'est branché
```mermaid
flowchart TD
  PY["faiss/python"] --> A["faiss/"]
  C["c_api"] --> A
  A <--> G["faiss/gpu"]
  CT["contrib"] --> A
  B["benchs"] --> A
  CM["CMakeLists.txt"] --> A
```

## Essayer
Aucune commande dans le README : des paquets Anaconda précompilés (faiss-cpu, faiss-gpu, faiss-gpu-cuvs) sont cités, détails dans INSTALL.md.

## Coût et pièges
Gratuit. Dépend d'une bibliothèque BLAS ; le GPU exige CUDA ou ROCm. Les index approchés demandent un réglage entre qualité, vitesse et mémoire.

## Ce que ce n'est pas
Pas une base de données vectorielle : pas de serveur, de métadonnées ni de filtrage de documents décrits. La précision baisse avec la compression.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter : la brique de référence pour la recherche vectorielle d'un RAG ou d'une déduplication, sans serveur à exploiter.

