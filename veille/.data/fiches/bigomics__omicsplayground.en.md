# bigomics/omicsplayground

> **R/Shiny platform** to explore omics data without coding, aimed at biologists.

## The problem
Biologists depend on a bioinformatician to visualize and analyze their data.

## What it actually does
An offline preparation step filters, normalizes and precomputes pgx files.
A Shiny interface, in Basic or Expert mode, loads tables per module: pathways, WGCNA, MOFA.
Example data is included and an upload lets you analyze your own.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/pgxcreate_op.R"] --> DAT["data/ fichiers pgx"]
  SCR["tools/scripts"] --> DAT
  DAT --> APP["components/app Shiny"]
  ETC["etc/DEFAULTS.yml"] --> APP
  APP --> PATH["board.pathway"]
  APP --> WG["board.wgcna"]
  DOC["docker/Dockerfile"] --> APP
```

## Trying it
```bash
docker pull bigomics/omicsplayground
docker run --rm -p 4000:3838 bigomics/omicsplayground
```

## Cost and gotchas
The image requires 5 to 8 GB of disk. Installing from source requires R, in-house packages and a Python through reticulate.

## What it is not
It is not a raw reads processing pipeline.
The license is not identified by GitHub: read it before commercial use.

## Alternatives
No alternative named in the README.

## For you
Watch if you touch bioinformatics: a good example of precomputed computation then served by Shiny, license to be clarified.
