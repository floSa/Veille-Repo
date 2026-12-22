# base/base

> **Implementation and node** of the Base Ethereum rollup, for blockchain operators and developers.

## The problem
Running a Base node or testing against the chain requires the derivation, execution and batch submission components.

## What it actually does
The node reads data from Ethereum L1, derives the L2 state from it and coordinates execution and sequencing. The repository also contains the batcher, block building (Flashblocks), the proof and challenge services, and native precompiles. Local devnets are provided.

## How it is wired
```mermaid
flowchart TD
  OP["Opérateur"] --> NB["bin/node/src/main.rs"]
  NB --> L1["Ethereum L1"]
  DR["Dérivation L1"] --> EP["Engine processor"]
  SC["Sequencer coordinator"] --> EP
  BT["Batcher service"] --> L1
  PP["proof/driver/src/pipeline.rs"] --> PR["Proof proposer"]
  CH["Dispute challenger"] --> PP
```

## Trying it
```bash
curl -fsSL https://raw.githubusercontent.com/base/base/main/baseup/install | bash
docker compose up --build
NETWORK_ENV=.env.sepolia docker compose up --build
```

## Cost and gotchas
You must set `BASE_NODE_L1_ETH_RPC` and `BASE_NODE_L1_BEACON`, so you need L1 access. The required hardware is deferred to the documentation.

## What it is not
Neither a wallet nor an application SDK. The README's promises about fees and latency concern the network, not your node.

## Alternatives
None cited in the README.

## For you
Skip for a data or AI profile: it is blockchain infrastructure unrelated to your uses.
