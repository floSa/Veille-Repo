# cynkra/constructive

> **R package that generates readable code to recreate an existing object.**

## The problem
`dput()` and `deparse()` produce unreadable code for factors, dates or grouped tables.

## What it actually does
`construct()` uses idiomatic constructors (`factor`, `as.Date`, `data.frame`).
`opts_*()` options choose the form; `construct_diff()` compares two objects.
Extensible to new classes.

## How it is wired
```mermaid
flowchart TD
  I["new_class_template.R"] --> R["R/ constructeurs"]
  R --> C["constructive.cpp"]
  R --> M["man/"]
  M --> P["_pkgdown.yml"]
  V["vignettes"] --> P
  T["tests/testthat"] --> R
```

## Trying it
```bash
Rscript -e "install.packages('constructive')"
```
The command wraps the R call from the README.

## Cost and gotchas
Free; license to be checked. Requires R.
Environments rebuilt from memory addresses are not reproducible from one session to another.

## What it is not
Not a serialization format: perfect fidelity is not guaranteed for environments and external pointers.
Nothing for Python.

## Alternatives
No repository named; the README only compares with `dput()` and `waldo::compare()`.

## For you
Worth watching if you do R: handy for reproducible examples and snapshot tests; irrelevant in pure Python.
