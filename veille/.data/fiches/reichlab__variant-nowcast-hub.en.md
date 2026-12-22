# reichlab/variant-nowcast-hub

> **Collaborative hub for SARS-CoV-2 variant forecasts** in the United States, for modeling teams.

## The problem
Models produced separately cannot be compared without common targets, formats and evaluation.

## What it actually does
Collects clade frequencies weekly in parquet format, by state and by day.
Validates submissions, then evaluates them after 90 days (Brier and energy score proposed).
The data is also published in a public S3 bucket.

## How it is wired
```mermaid
flowchart TD
  TK["hub-config/tasks.json"] --> MO["model-output"]
  MM["model-metadata"] --> SRC["src/"]
  MO --> SRC
  TS["target-data/time-series"] --> OR["oracle-output"]
  OR --> SCO["auxiliary-data/scores"]
  MO --> SCO
```

## Trying it
```bash
# code R donné par le README
library(hubData)
hub_bucket <- s3_bucket("covid-variant-nowcast-hub")
hub_con <- hubData::connect_hub(hub_bucket, file_format = "parquet", skip_checks = TRUE)
```

## Cost and gotchas
Reading with R (hubData) or Python (Polars). The evaluation plan is announced as still being drafted.

## What it is not
It is not a forecasting model.
It is not a generic hub: it targets variants in the United States.

## Alternatives
No alternative named in the README.

## For you
Watch for its protocol: a concrete example of multi-team evaluation of probabilistic forecasts, to transpose.
