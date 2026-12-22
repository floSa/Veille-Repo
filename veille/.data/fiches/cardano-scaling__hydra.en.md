# cardano-scaling/hydra

> **Layer-two solution** for Cardano, aiming at fast transactions between participants.

## The problem
A blockchain's main layer limits throughput and latency, with fees per transaction.

## What it actually does
`hydra-node` runs a coordinated Head protocol, connects to the other nodes and to the Cardano chain.
WebSocket and HTTP API, example terminal client `hydra-tui`, state persisted locally.
Statically configured network, a single Head per node.

## How it is wired
```mermaid
flowchart TD
  TUI["hydra-tui"] --> API["API WebSocket/HTTP"]
  API --> NODE["hydra-node"]
  NODE --> TX["hydra-tx"]
  NODE --> PL["hydra-plutus"]
  NODE --> BL["hydra-cardano-api"]
  BL --> CA["Cardano Node"]
  BL --> OBS["hydra-chain-observer"]
```

## Trying it
```bash
docker pull ghcr.io/cardano-scaling/hydra-node
docker run --rm ghcr.io/cardano-scaling/hydra-node --help
```

## Cost and gotchas
Cardano node and wallet required. Use on mainnet with real funds at your own risk.
Read the known issues before any use; about 136 open tickets.

## What it is not
Not a general solution for any blockchain.
Not a finished system: direct opening, mesh network and multiple Heads are missing.

## Alternatives
None named in the README.

## For you
Skip: Cardano-specific blockchain infrastructure, outside the data and MLOps scope.
