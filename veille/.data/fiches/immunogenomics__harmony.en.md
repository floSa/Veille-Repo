# immunogenomics/harmony

> **R package** that corrects batch effects in single-cell data.

## The problem
Samples from different batches or donors cluster by origin rather than by biology.
Joint analysis becomes misleading.

## What it actually does
`RunHarmony` adjusts PCA embeddings according to one or more covariates.
It is used alone or with Seurat and SingleCellExperiment.
The core is in C++ called through Rcpp; OpenBLAS markedly improves performance.

## How it is wired
```mermaid
flowchart TD
  RH["R/RunHarmony.R"] --> OPT["harmony_option.R"]
  RH --> UI["R/ui.R"]
  RH --> RX["RcppExports.R"]
  RX --> HC["src/harmony.cpp"]
  HC --> UT["src/utils.cpp"]
  TST["test_integration.R"] --> RH
```

## Trying it
```r
install.packages("harmony")
library(harmony)
my_harmony_embeddings <- RunHarmony(my_pca_embeddings, meta_data, "dataset")
```

## Cost and gotchas
R 4.2 or later. Beyond 10 million cells, see the OpenMP notes in `PERFORMANCE.md`.
License present but not identified.

## What it is not
It is not a complete analysis pipeline: the PCA must be computed beforehand.
The correction applies to the embeddings, not to the expression matrix.

## Alternatives
- harmonypy: for Python users.

## For you
Worth watching: useful if you touch transcriptomics or batch correction, otherwise of no use; in that case prefer harmonypy in Python.
