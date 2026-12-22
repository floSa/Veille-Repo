# exploratory-io/exploratory_func

> **R package of functions** for analysis and preparation, for the Exploratory tool.

## The problem
Chaining import, modeling and statistical tests in a tidy framework requires a lot of glue code.

## What it actually does
Imports data (Google Sheets, S3, Presto), builds models (linear, XGBoost, CHAID) and runs analyses (k-means, Prophet, ANCOVA). `testthat` tests cover the package.

## How it is wired
```mermaid
flowchart TD
  S3["R/aws_s3.R"] --> IMP["R/importer.R"]
  PRE["R/presto.R"] --> IMP
  IMP --> BM["R/build_model.R"]
  BM --> XGB["build_xgboost.R"]
  IMP --> KM["R/kmeans.R"]
  TEST["tests/testthat"] --> BM
```

## Trying it
```r
install.packages("devtools")
devtools::install_github("exploratory-io/exploratory_func")
library(exploratory)
```

## Cost and gotchas
Free, but you need R and an installation from GitHub. License not recognized by GitHub.

## What it is not
It is not the Exploratory application itself, and the README does not document the functions.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you use Exploratory: documentation too thin compared with established R packages.
