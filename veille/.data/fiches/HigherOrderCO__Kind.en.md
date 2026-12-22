# HigherOrderCO/Kind

> **A minimal proof checker** written in Haskell, for those curious about languages and formal logic.

## The problem
Formally proving properties of a program requires a dedicated type checker.

## What it actually does
A Haskell rewrite of the old JavaScript version. The `kind` command checks and runs terms.
Based on the code: parsing, typing with equality and reduction, printing, JavaScript generation.

## How it is wired
```mermaid
flowchart TD
  M["app/Main.hs"] --> CLI["src/Kind/CLI.hs"]
  CLI --> P["src/Kind/Parse.hs"]
  P --> C["src/Kind/Check.hs"]
  C --> E["src/Kind/Equal.hs"]
  E --> R["src/Kind/Reduce.hs"]
  R --> JS["src/Kind/CompileJS.hs"]
```

## Trying it
No precise commands: the README says to clone and install the project, then use `kind`.

## Cost and gotchas
Haskell tooling to install. The README announces active development, but the last push dates from January 2025 and the documentation is still to be written.

## What it is not
Not a documented or stable proof assistant. The examples are on KindBook, outside this repository.

## Alternatives
None named in the README.

## For you
Skip it: without documentation or recent activity, learning it would cost more than what you would get out of it for data or MLOps.
