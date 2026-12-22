# IntersectMBO/plutus

> **Cardano's contract language** and its compiler from Haskell, for blockchain developers.

## The problem
Writing contracts on a ledger requires a language whose behavior is precisely defined and verifiable.

## What it actually does
The repository contains the implementation, specification and mechanized metatheory of Plutus Core.
Plutus Tx compiles Haskell to Plutus Core through a GHC plugin.
Conformance suites, benchmarks and Agda proofs check the core.

## How it is wired
```mermaid
flowchart TD
  F["plutus-tx-plugin"] --> IR["plutus-ir"]
  F --> TX["plutus-tx"]
  IR --> PC["plutus-core"]
  PC --> UP["untyped-plutus-core"]
  TX --> L["plutus-ledger-api"]
  L --> PC
  AG["plutus-metatheory"] --> UP
  CF["plutus-conformance"] --> PC
```

## Trying it
```bash
nix develop
```

## Cost and gotchas
Real requirements: Haskell and Nix. Packages are consumed via CHaP. Steep learning curve.

## What it is not
Not a Cardano node nor a beginner's guide: the README sends users to separate documentation.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: blockchain and Haskell, with no overlap with data or MLOps, unless you are curious about formal verification.
