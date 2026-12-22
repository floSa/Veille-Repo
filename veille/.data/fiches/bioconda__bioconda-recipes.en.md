# bioconda/bioconda-recipes

> **Conda recipes** of the Bioconda channel, for installing bioinformatics software on Linux and macOS.

## The problem
Installing bioinformatics tools by hand is tedious and hardly reproducible.

## What it actually does
Hosts thousands of recipes in `recipes/` (`meta.yaml`, `build.sh`). Azure and CircleCI pipelines build each submission, and a nightly job republishes what failed.

## How it is wired
```mermaid
flowchart TD
  R["recipes/ meta.yaml build.sh"] --> A["azure-pipeline.yml"]
  M[".mergify.yml"] --> A
  A --> N["azure-pipeline-nightly.yml"]
  C[".circleci/config.yml"] --> N
  S["scripts/"] --> R
  G["GUIDELINES.md"] --> R
```

## Trying it
No command documented in the README: see bioconda.github.io.

## Cost and gotchas
Free. Linux and macOS channels only; some recipes still fail to build.

## What it is not
Neither analysis software nor a package manager: these are the recipes, conda does the installation. The MIT license covers the repository, not the packaged software.

## Alternatives
undocumented

## For you
Watch it if you touch genomics: it is the usual source of reproducible conda environments in bioinformatics.
