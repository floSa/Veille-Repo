# lmu-osc/Collaborative-RStudio-GitHub

> **Quarto tutorial on collaboration** with Git, GitHub and RStudio, for beginner researchers.

## The problem
Fork, commit and pull request remain abstract without a shared project to practise on.

## What it actually does
Step-by-step guide from forking to updating from the original repository.
Each participant adds a parameter file for an imaginary bird.
A document then aggregates all merged contributions into a chart.

## How it is wired
```mermaid
flowchart TD
  IDX["index.qmd"] --> FORK["fork"]
  FORK --> CLONE["clone"]
  CLONE --> COMMIT["commit"]
  COMMIT --> PAR["params/params-tmpl.R"]
  COMMIT --> MERGE["push puis merge"]
  MERGE --> PLOT["plot-trait-evolution.qmd"]
```

## Trying it
No command documented in the README: the steps are in the tutorial.

## Cost and gotchas
GitHub account, RStudio and Git required. CC-BY-SA-4.0 license: share alike.

## What it is not
It is not an advanced Git course.
It is not the introduction to Git, which precedes it.

## Alternatives
No alternative named in the README.

## For you
Skip it if you master Git; useful only for training colleagues who work in R.
