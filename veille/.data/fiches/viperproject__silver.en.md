# viperproject/silver

> **The intermediate verification language** of the Viper project, for formal verification researchers.

## The problem
Verification tools need a common language between source programs and solvers.
Without it, each tool reinvents its own translation.

## What it actually does
Defines the Silver language of ETH Zurich's Viper project.
The main code is in `src/main`, covered by a large test suite in `src/test`.
The syntax is documented in LaTeX, and highlighting is provided for LaTeX and editors.

## How it is wired
```mermaid
flowchart TD
SBT["build.sbt"] --> MAIN["src/main"]
PLUG["project/plugins.sbt"] --> SBT
MAIN --> TEST["src/test"]
SYN["documentation/syntax"] --> MAIN
MAIN --> HL["util/highlighting"]
```

## Trying it
No command documented in the README, which points to Viper's getting started guide.

## Cost and gotchas
Plan for a Scala and sbt toolchain, outside the usual prerequisite lists.
MPL-2.0 license: file-level copyleft.

## What it is not
Not a complete ready-to-use verifier on its own.
The README is very short.

## Alternatives
None named in the README.

## For you
Skip, because formal program verification is far from a data and MLOps profile.
