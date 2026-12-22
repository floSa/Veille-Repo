# ergoplatform/ergo

> **Reference node of the Ergo proof-of-work cryptocurrency, in Scala.**

## The problem
Taking part in the Ergo network without trusting a third party requires validating blocks yourself.

## What it actually does
Implements the protocol: ErgoScript contracts, Autolykos2 proof of work, wallet.
Offers snapshot-based bootstrap, NiPoPoW and a stateless mode for limited machines.
Separate modules: `ergo-core`, `ergo-wallet` and `avldb`.

## How it is wired
```mermaid
flowchart TD
  CORE["ergo-core"] --> SM["src/main - nœud"]
  WAL["ergo-wallet"] --> SM
  AVL["avldb"] --> CORE
  SM --> ST["src/test"]
  SM --> IT["src/it - Docker"]
```

## Trying it
Building and running: see the official documentation. Tests cited:
```bash
sbt test
```

## Cost and gotchas
Substantial disk and memory for a full node; a synchronised clock and a trusted machine are required.
The "lots of RAM" prerequisite is an estimate: the README gives no figures.

## What it is not
Neither a consumer wallet nor investment advice.
No protection against side-channel attacks.

## Alternatives
None named in the README for the node.

## For you
Skip: blockchain, outside the data and AI scope.
