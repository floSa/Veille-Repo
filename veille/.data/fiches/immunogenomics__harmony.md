---
schema: 1
depot: immunogenomics/harmony
source_readme_sha: 4bcb02518edf3cb7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# immunogenomics/harmony

> **Paquet R** qui corrige les effets de lot dans des données de cellules uniques.

## Le problème
Des échantillons de différents lots ou donneurs se regroupent par origine plutôt que par biologie.
L'analyse conjointe devient trompeuse.

## Ce que ça fait vraiment
`RunHarmony` ajuste des embeddings PCA selon une ou plusieurs covariables.
Il s'utilise seul ou avec Seurat et SingleCellExperiment.
Le noyau est en C++ appelé par Rcpp ; OpenBLAS améliore nettement les performances.

## Comment c'est branché
```mermaid
flowchart TD
  RH["R/RunHarmony.R"] --> OPT["harmony_option.R"]
  RH --> UI["R/ui.R"]
  RH --> RX["RcppExports.R"]
  RX --> HC["src/harmony.cpp"]
  HC --> UT["src/utils.cpp"]
  TST["test_integration.R"] --> RH
```

## Essayer
```r
install.packages("harmony")
library(harmony)
my_harmony_embeddings <- RunHarmony(my_pca_embeddings, meta_data, "dataset")
```

## Coût et pièges
R 4.2 ou plus. Au-delà de 10 millions de cellules, voir les notes OpenMP de `PERFORMANCE.md`.
Licence présente mais non identifiée.

## Ce que ce n'est pas
Ce n'est pas un pipeline d'analyse complet : la PCA doit être calculée avant.
La correction porte sur les embeddings, pas sur la matrice d'expression.

## Alternatives
- harmonypy : pour les utilisateurs Python.

## Pour toi
À surveiller : utile si tu touches à la transcriptomique ou à la correction de lots, sinon sans usage ; préfère alors harmonypy en Python.

