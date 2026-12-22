# PRQL/prqlc-r

> **R bindings for the PRQL compiler** to write pipeline queries compiled into SQL.

## The problem
Nested SQL reads poorly for chained transformations.

## What it actually does
`prql_compile()` translates PRQL (version 0.13.5) into SQL via the Rust library `prqlc`. A knitr engine allows PRQL blocks in documents, and `tidyquery` can convert the SQL into dplyr.

## How it is wired
```mermaid
flowchart TD
  KN["R/knitr-engine.R"] --> CMP["R/compile.R"]
  CMP --> WR["000-wrappers.R"]
  WR --> INIT["src/init.c"]
  INIT --> LIB["src/rust/src/lib.rs"]
  CONF["configure"] --> PREP["tools/prep-lib.R"]
  PREP --> LIB
```

## Trying it
```r
install.packages("prqlr")
library(prqlr)
"from mtcars | filter cyl > 6" |> prql_compile() |> cat()
```

## Cost and gotchas
R 4.2.0+; building from source requires Rust 1.84.0+, avoidable with the binaries.

## What it is not
It is not a query engine: it generates SQL, to be run elsewhere.

## Alternatives
No alternative named in the README.

## For you
Skip in Python: PRQL is worth a look for SQL analyses, but this package only serves R users.
