# chris-mcginnis-ucsf/DoubletFinder

> R package that detects doublets in single-cell RNA sequencing data.

## The problem
Two cells captured together pass for one and distort analyses.

## What it actually does
Generates artificial doublets, merges them with the data, runs a PCA then computes the proportion of artificial neighbors (pANN).
Classifies cells according to the expected number of doublets.
Chooses pK by parameter sweep and bimodality coefficient, on a preprocessed Seurat object.

## How it is wired
```mermaid
flowchart TD
  S["Objet Seurat"] --> D["doubletFinder.R"]
  S --> P["paramSweep.R"]
  P --> SU["summarizeSweep.R"]
  SU --> K["find.pK.R"]
  H["modelHomotypic.R"] --> D
  K --> D
  D --> OUT["Objet Seurat annoté"]
```

## Trying it
```bash
Rscript -e "remotes::install_github('chris-mcginnis-ucsf/DoubletFinder', force = TRUE)"
```

## Cost and gotchas
You need R and Seurat; pK is tuned for each dataset. Do not apply it to aggregated distinct samples.

## What it is not
It hardly detects homotypic doublets, and its performance drops on transcriptionally homogeneous data. No declared license.

## Alternatives
- Scrublet: in Python.
- scDblFinder: another option in R.
- Solo: a semi-supervised deep learning approach.

## For you
Skip unless you have a single-cell bioinformatics assignment: the tool is very specialized and unlicensed.
