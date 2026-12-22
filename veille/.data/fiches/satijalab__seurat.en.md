# satijalab/seurat

> **R toolkit for analyzing single-cell genomics data.**

## The problem
Per-cell expression matrices are large and noisy.
Preprocessing, integrating and clustering them requires dedicated methods.

## What it actually does
R functions for preprocessing, dimensionality reduction, clustering, integration and differential expression.
Heavy computations in C++ via Rcpp.
Version 5 adds spatial, multimodal and large-scale analysis, while remaining backward compatible.

## How it is wired
```mermaid
flowchart TD
  user["Session R"] --> api["R/"]
  api --> pre["preprocessing.R"]
  api --> clu["clustering.R"]
  api --> intg["integration.R"]
  api --> rcpp["RcppExports.R"]
  rcpp --> cpp["src/*.cpp"]
```

## Trying it
No command documented: installation and tutorials are at satijalab.org/seurat.

## Cost and gotchas
Free; you need R, and memory depends on dataset size.
The license is not identified by GitHub.

## What it is not
It is not a Python package.
It is not a pipeline starting from raw sequencing reads.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: a reference to know if an engagement touches cell biology, otherwise too specialized.
