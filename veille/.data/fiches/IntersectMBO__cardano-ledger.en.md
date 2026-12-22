# IntersectMBO/cardano-ledger

> **Formal specifications and Haskell implementation of the Cardano blockchain ledger.**

## The problem
The rules of a financial ledger must be precise, verifiable and evolve without breaking history.

## What it actually does
Gathers for each era, from Byron to Conway, the specifications, executable models and Haskell code.
Publishes the CDDL serialisation schemas and the LaTeX documents.
Shared libraries carry the types, encoding and rules.
The machine-checked specification is complete for Conway, partial before.

## How it is wired
Simplified diagram based on the card.
```mermaid
flowchart TD
  SPEC["eras/*/formal-spec"] --> IMPL["eras/*/impl"]
  IMPL --> CDDL["cddl-files"]
  IMPL --> TEST["test-suite"]
  LIB["libs/cardano-ledger-core"] --> IMPL
  BIN["libs/cardano-ledger-binary"] --> IMPL
  NIX["nix/"] --> IMPL
```

## Trying it
```bash
nix build .#specs
nix develop
cabal test all
```

## Cost and gotchas
Real requirements: Nix and Haskell; configure the cache to avoid very long compilations (the RAM is an estimate for this type of build).
The README describes the software as a pre-release, without the usual support.

## What it is not
Neither a Cardano node to run nor an application SDK: it is the ledger rules layer.

## Alternatives
No alternative repository named in the README.

## For you
Skip outside blockchain: the formal specification then tests method is instructive but too far from MLOps.
