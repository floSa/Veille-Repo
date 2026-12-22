# insightsengineering/teal.modules.clinical

> **R Shiny modules** for the standard tables and graphs of CDISC clinical trials.

## The problem
Reprogramming the same clinical outputs for every study costs time.

## What it actually does
Forest plots, Kaplan-Meier, MMRM, logistic and Cox regressions, patient profiles.
Each `tm_` file defines a Shiny module; most rely on `tern`.

## How it is wired
```mermaid
flowchart TD
  D["data/tmc_ex_adsl.rda"] --> T["R/tm_t_summary.R"]
  T --> U["R/utils.R"]
  G["R/tm_g_km.R"] --> U
  A["R/tm_a_mmrm.R"] --> V["R/validate_standard_inputs.R"]
  T --> TT["tests/testthat"]
```

## Trying it
```r
install.packages('teal.modules.clinical')
pak::pak("insightsengineering/teal.modules.clinical")
```

## Cost and gotchas
Requires R and data in CDISC format.
A Shinylive demo lets you try it without installing.

## What it is not
Not a regulatory validation of your results.
Of little use outside clinical trials.

## Alternatives
Not documented.

## For you
Watch if you work in pharma with R; otherwise of no use, because everything assumes CDISC.
