# ccao-data/model-res-avm

> The Cook County assessor's **property valuation model**, built on LightGBM and fully documented.

## The problem
Estimating the value of unsold homes fairly and in a way the public can verify.

## What it actually does
A pipeline of R scripts orchestrated by DVC: ingestion, training with rolling-origin cross-validation and Bayesian tuning, assessment, evaluation (RMSE, MAPE, COD, PRD), SHAP values, Quarto reports and export. Model and feature choices are justified in the README.

## How it is wired
```mermaid
flowchart TD
  DVC["dvc.yaml"] --> ING["00-ingest.R"]
  ING --> TRN["01-train.R"]
  PAR["params.yaml"] --> TRN
  TRN --> ASS["02-assess.R"]
  ASS --> EVA["03-evaluate.R"]
  TRN --> INT["04-interpret.R"]
  EVA --> FIN["05-finalize.R"]
  INT --> FIN
```

## Trying it
No command in the available excerpt: see the "Installation" section and `dvc.yaml`.

## Cost and gotchas
R code with DVC; the data comes from Athena and S3, and uploading results is reserved for CCAO staff. AGPL-3.0 license, restrictive for a service.

## What it is not
It is not a general-purpose estimator: variables and rules are specific to Cook County. Exact hardware requirements are missing from the excerpt read.

## Alternatives
- XGBoost: tested by the team, rejected for lack of native categorical handling.
- CatBoost: also tested before settling on LightGBM.

## For you
Worth watching as a case study: the justification of choices, the assessment fairness metrics and the DVC breakdown are reusable even without R.
