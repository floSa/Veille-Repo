# rfordatascience/tidytuesday

> **A real dataset published every week to practice data wrangling and visualization.**

## The problem
Classic exercise datasets are worn out and too clean. Finding real, documented data every week takes time.

## What it actually does
Every Monday a new dataset arrives with its source and an associated article, filed by year in `data/`. You work with it in R, Python or Julia. Contributors propose datasets through dedicated guides, and a Quarto site presents the project. Organized by the Data Science Learning Community.

## How it is wired
```mermaid
flowchart TD
  idea["dataset_idea.md"] --> pr["pr_instructions.md"]
  pr --> review["dataset_review.md"]
  review --> data["data/2026"]
  data --> readme["README.md"]
  readme --> ann["dataset_announcements.md"]
  quarto["_quarto.yml"] --> idx["index.qmd"]
```

## Trying it
No command documented in the README: follow the instructions of the weekly post or download the data from GitHub.

## Cost and gotchas
Free, under CC0-1.0 for the repository. Provenance varies from week to week: check the source before any serious reuse.

## What it is not
Not a reference dataset for evaluating models. The README advises against drawing causal conclusions from it.

## Alternatives
No alternative named in the README.

## For you
Keep it at hand for demos, training or pipeline tests: real, varied, public-domain data.
