# moodymudskipper/powerjoin

> **Enhanced dplyr joins** in R, with checks, conflict handling and fuzzy joins.

## The problem
A silent join duplicates rows or renames columns without warning.

## What it actually does
`check_specs()` ignores, informs, warns or aborts on duplicates, unmatched keys, types.
`conflict` merges columns with the same name; `fill` fills the unmatched ones.
Offers fuzzy joins by formula, recursive joins and key preprocessing.

## How it is wired
```mermaid
flowchart TD
  PP["R/preprocess.R"] --> PJ["R/power_join_mutate.R"]
  PJ --> CK["R/check.R"]
  PJ --> CO["R/conflict.R"]
  CO --> CA["R/coalesce.R"]
  PJ --> FZ["R/fuzzy.R"]
  FZ --> EQ["extended-equality.R"]
```

## Trying it
```bash
Rscript -e 'install.packages("powerjoin")'
```
The README gives the R call `install.packages("powerjoin")`.

## Cost and gotchas
Free, requires R. Fuzzy joins compute a cartesian product, expensive on large volumes.

## What it is not
Does not replace dplyr, it extends it.
Replaces the old safejoin package.

## Alternatives
- safejoin: predecessor, to be avoided according to the README.

## For you
Keep an eye on it if you work in R: joins that fail loudly avoid data errors.
