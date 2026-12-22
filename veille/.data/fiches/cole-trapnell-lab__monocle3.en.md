# cole-trapnell-lab/monocle3

> **R toolkit** for single-cell RNA-Seq analysis, for biologists and bioinformaticians.

## The problem
Clustering thousands of cells and reconstructing their differentiation trajectories requires specialised methods.

## What it actually does
Loads the data, preprocesses, reduces dimensions, clusters cells, looks for markers, learns trajectories and plots them.
With BPCells, the count matrix can stay on disk to handle larger datasets.

## How it is wired
```mermaid
flowchart TD
  IO["load_cellranger_data.R"] --> PP["preprocess_cds.R"]
  PP --> RD["reduce_dimensions.R"]
  RD --> CC["cluster_cells.R"]
  CC --> LG["learn_graph.R"]
  LG --> VIS["plotting.R"]
  CPP["src/clustering.cpp"] --> CC
```

## Trying it
```bash
remotes::install_github("bnprks/BPCells/r")
```
R command; the rest of the installation is on the project website.

## Cost and gotchas
Free; R, Bioconductor and CRAN packages and the HDF5 library are required. In memory by default, large datasets need a lot of RAM.

## What it is not
Not a Python tool or a read alignment pipeline.
Changing the BPCells matrix means also updating its row-ordered copy.

## Alternatives
- None cited in the README.

## For you
Watch: relevant only if you touch cell bioinformatics; its on-disk storage choices are worth a look.
