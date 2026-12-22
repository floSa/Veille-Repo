# carob-data/carob

> **ETL pipeline in R** that standardizes agricultural research data, for analysts and modelers.

## The problem
Agricultural trials and surveys use different formats, variable names and units.
They cannot be aggregated as they are.

## What it actually does
One R script per dataset converts it according to the terminag standard.
The standardized datasets are aggregated into larger collections, for predictive analysis.
CC-licensed data can be downloaded from carob-data.org or with the caramba package.

## How it is wired
```mermaid
flowchart TD
  TPL["scripts/_template.R"] --> AGR["scripts/agronomy"]
  TPL --> CAS["scripts/varieties_cassava"]
  TODO["scripts/_todo"] --> AGR
  BSH["build_carob.sh"] --> CAS
  REFS["references/"] --> DOCS["docs/_build"]
  AGR --> T2["tier2/"]
```

## Trying it
```bash
# commandes R données par le README
remotes::install_github("carob-data/carobiner")
ff <- carobiner::make_carob(path)
```

## Cost and gotchas
R required. Code under GPL-3.0; the data license depends on each source.

## What it is not
It is not a prediction model.
Not all the data can be downloaded freely.

## Alternatives
No alternative named in the README.

## For you
Watch for an agricultural ML project: already harmonized tabular data, useless outside that domain.
