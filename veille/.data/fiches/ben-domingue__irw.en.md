# ben-domingue/irw

> **Warehouse of standardized item responses**, for psychometrics research.

## The problem
Questionnaire response datasets come in heterogeneous formats, which hampers comparisons.

## What it actually does
The repository contains one conversion script per dataset, the metadata pipeline, item text extraction, tagging and automated discovery. The format is long (`id`, `item`, `resp`), validated by `irw-validate`. The data are on Redivis, published after human review.

## How it is wired
```mermaid
flowchart TD
  STD["datastandard.md"] --> DATA["data/"]
  AF["automated_finding"] --> DATA
  DATA --> VAL["irw_validate"]
  VAL --> RED["red_up"]
  DATA --> META["metadata"]
  META --> TAGS["tags"]
  META --> IT["itemtext"]
```

## Trying it
```bash
python -m pip install irw
```
Then `irw.fetch("agn_kay_2025")` in Python.

## Cost and gotchas
The Python package requires a Redivis login on first use; the R one reads the tables without an account. Licenses vary by dataset: check the data dictionary.

## What it is not
It is not the data itself, which is on Redivis. The code repository declares no license.

## Alternatives
No alternative named in the README.

## For you
Watch if you work on evaluation, IRT or item benchmarks: harmonized data and a reusable validator, license to check dataset by dataset.
