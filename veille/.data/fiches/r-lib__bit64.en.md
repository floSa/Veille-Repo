# r-lib/bit64

> **R package** that adds 64-bit integer vectors.

## The problem
R has no native 64-bit integer type, which is awkward for large identifiers.

## What it actually does
Defines the `integer64` class.
The R code calls C routines for arithmetic, sorting and hashing.

## How it is wired
```mermaid
flowchart TD
  I["R/integer64.R"] --> O["R/ops64.R"]
  I --> H["R/hash64.R"]
  O --> C["src/integer64.c"]
  H --> CH["src/hash64.c"]
  I --> T["tests/testthat"]
```

## Trying it
No command documented.

## Cost and gotchas
Requires R. The catalog indicates no license: check the package metadata.

## What it is not
Not a native R type: not all functions necessarily handle it.

## Alternatives
Not documented.

## For you
Skip as a watch topic: a low-level R building block, which only matters if you read 64-bit identifiers in R.
