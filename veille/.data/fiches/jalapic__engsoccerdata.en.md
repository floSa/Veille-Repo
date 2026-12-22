# jalapic/engsoccerdata

> **R package of historical English and European football results since 1871.**

## The problem
Clean, consistent sports results over a century take a long time to gather yourself.

## What it actually does
Provides match datasets: England since 1888, FA Cup since 1871, several European leagues, MLS.
Functions compute standings, head-to-heads and scores.
MLS, South Africa and cups stop around 2016-2017.

## How it is wired
```mermaid
flowchart TD
  CS["data-raw CSV"] --> MU["munge/england_munge.R"]
  MU --> RD["data rda"]
  RD --> MT["maketable.R"]
  RD --> GB["games_between.R"]
  CU["england_current.R"] --> RD
```

## Trying it
```bash
# dans R
# library(devtools); install_github("jalapic/engsoccerdata")
```

## Cost and gotchas
Free for non-commercial use only, with citation requested. Ignore the README's workaround that disables SSL verification.

## What it is not
It is not a live feed nor certified data: the author has not finished their checks. Coverage is uneven across competitions.

## Alternatives
- footballcsv/en-england: cited data source, in CSV.

## For you
Worth watching as a practice dataset for series or sports forecasting models, outside commercial use.
