# IntersectMBO/ouroboros-consensus

> **Haskell implementation** of the Ouroboros consensus algorithms, used by Cardano nodes.

## The problem
A chain node must pick the right chain, validate blocks and survive protocol era changes.

## What it actually does
Five libraries: generic consensus, protocols, Cardano integration, network diffusion and LSM backend. Blocks are validated, then ChainDB selects and persists the chain. A combinator handles hard forks. Tools analyse or generate chains.

## How it is wired
```mermaid
flowchart TD
  CARD["Cardano.hs"] --> HF["Combinator.hs"]
  HF --> VAL["validation"]
  VAL --> CDB["ChainDB Impl.hs"]
  CDB --> IMM["ImmutableDB.hs"]
  CDB --> VOL["VolatileDB.hs"]
  CDB --> MEM["Mempool API.hs"]
  MEM --> FORGE["Forging.hs"]
```

## Trying it
```bash
cabal build all
cabal test all
cabal run db-analyser
```

## Cost and gotchas
Haskell toolchain with Cabal, possibly Nix, and the CHaP package repository. The memory needed is not quantified in the README; expect heavy compilations.

## What it is not
It is not a complete Cardano node. The `unstable-` sub-libraries may break without a version change.

## Alternatives
No alternative named in the README.

## For you
Skip: blockchain infrastructure in Haskell, far from a data profile; useful only for studying a strongly typed architecture with formal specification.
