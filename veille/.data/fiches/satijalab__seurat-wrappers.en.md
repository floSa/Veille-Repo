# satijalab/seurat-wrappers

> **Community single-cell analysis methods plugged into Seurat, in R.**

## The problem
Each single-cell method imposes its own format and its own conversions from a Seurat object.

## What it actually does
Wraps external methods (Monocle 3, Harmony, LIGER, fastMNN, ALRA, PaCMAP, RNA velocity, etc.) so they can be applied to Seurat objects. Each has its own vignette.

## How it is wired
```mermaid
flowchart TD
  SO["Objet Seurat"] --> FM["R/fast_mnn.R"]
  SO --> LG["R/liger.R"]
  SO --> M3["R/monocle3.R"]
  IT["R/internal.R"] --> FM
  FM --> VG["docs/fast_mnn.Rmd"]
  TV["test-vignettes.sh"] --> VG
```

## Trying it
```bash
# commande R, pas shell
remotes::install_github('satijalab/seurat-wrappers')
```

## Cost and gotchas
Requires R and Seurat; each method brings its own dependencies. Installed from GitHub, 110 open issues.

## What it is not
Does not reimplement the methods: it calls them. It is not Seurat itself.

## Alternatives
None cited as a competitor in the README.

## For you
Watch it if you do single-cell bioinformatics in R; otherwise of no use.
