# broadinstitute/infercnv

> **R package** that infers copy number variations from single-cell expression data.

## The problem
Distinguishing tumor cells requires spotting chromosomal alterations.
Single-cell sequencing data does not give them directly.

## What it actually does
It compares tumor cells with normal references from an expression matrix.
It normalizes, reduces noise, looks for subclones, applies an HMM or a Bayesian network.
It produces heatmaps and Seurat objects.

## How it is wired
```mermaid
flowchart TD
  EX["example/run.R"] --> INF["R/inferCNV.R"]
  INF --> NR["noise_reduction.R"]
  INF --> SUB["tumor_subclusters.R"]
  INF --> HMM["inferCNV_HMM.R"]
  HMM --> BN["inferCNV_BayesNet.R"]
  INF --> HEAT["inferCNV_heatmap.R"]
```

## Trying it
No command documented in the README, which points to the wiki.

## Cost and gotchas
R required; the repository contains a Dockerfile and a WDL workflow.
The project is no longer supported; subcluster resolution must be tuned to avoid over-splitting.

## What it is not
It is not a direct measurement of the genome: it is an inference.
It is no longer a maintained project.

## Alternatives
- InferCNA: recommended by the authors.
- navinlabcode/copykat: recommended by the authors.
- kharchenkolab/numbat: recommended by the authors.

## For you
Skip for a new project: its own authors point to CopyKAT or Numbat.
