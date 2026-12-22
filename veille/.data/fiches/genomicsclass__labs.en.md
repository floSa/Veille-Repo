# genomicsclass/labs

> **Course in R** on data analysis for the life sciences, from statistics to genomics.

## The problem
Learning to analyze high-throughput biological data requires statistics and Bioconductor tools brought together.

## What it actually does
Collects the Rmd files of the book Data Analysis for the Life Sciences.
Covers inference, linear models, multiple testing, PCA, batch effects and machine learning.
Then Bioconductor workshops: RNA-seq, methylation, ChIP-seq.

## How it is wired
```mermaid
flowchart TD
  A2["inference/"] --> A3["linear/"]
  A4["matrixalg/"] --> A3
  A3 --> B1["advinference/"]
  B1 --> B2["highdim/"]
  B2 --> B3["batch/"]
  B1 --> C1["biocintro_5x/"]
```

## Trying it
No documented command: read http://genomicsclass.github.io/book/.

## Cost and gotchas
To compile the Rmd files, install the libraries and datasets chunk by chunk; no list is provided in the README.

## What it is not
Not an R package nor a pipeline.
Dated content: last push in early 2024.

## Alternatives
No alternative named in the README.

## For you
Keep it for revising statistics and batch effects, useful beyond biology; check the Bioconductor versions.
