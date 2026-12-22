# alephium/alephium

> **Reference implementation of a sharded proof-of-work blockchain, for node operators.**

## The problem
Proof-of-work chains scale poorly.
EVM-type contracts also expose known classes of attacks.

## What it actually does
Node in Scala with the BlockFlow algorithm on a stateful UTXO model.
The Ralph VM executes the contracts.
The `app` module assembles the node with HTTP API, WebSocket and wallet.

## How it is wired
```mermaid
flowchart TD
  CR["crypto/src"] --> PR["protocol/src"]
  PR --> FL["flow/src"]
  FL --> RA["ralph/src"]
  FL --> APP["app/src"]
  API["api/src"] --> APP
  WA["wallet/src"] --> APP
```

## Trying it
```bash
make assembly
make docker
make test
```

## Cost and gotchas
Java 11 or later, and SBT to compile. On mainnet only one broker is allowed, otherwise the node refuses to start.

## What it is not
It is not a library to integrate into an application.
The security and energy claims are the project's own.

## Alternatives
None cited; the README compares itself to Bitcoin and Ethereum.

## For you
Skip: blockchain, outside the data, AI and MLOps scope.
