# sigp/lighthouse

> Ethereum consensus client written in Rust, for node and validator operators.

## The problem
Taking part in Ethereum's proof of stake requires a client that follows and enforces the consensus rules.

## What it actually does
The beacon node syncs the chain over the network, stores it and applies the consensus rules.
A separate validator client signs attestations with BLS.
Exposes an HTTP API, with a slasher and side tools (accounts, boot node).
External security reviews and fuzzing are announced.

## How it is wired
```mermaid
flowchart TD
  M["lighthouse/src/main.rs"] --> BC["beacon_chain"]
  M --> VC["validator_client"]
  BC --> NET["network"]
  BC --> ST["store"]
  BC --> SP["state_processing"]
  VC --> BLS["crypto/bls"]
```

## Trying it
No command documented in the README, which points to the Lighthouse Book.

## Cost and gotchas
Free software, but validating requires staking funds and a continuously available machine.
The `stable` branch suits everyday use; `unstable` is for development.

## What it is not
Not a wallet or an execution client: it only covers the consensus layer.
It is not a chain data analysis tool.

## Alternatives
No other client named in the README.

## For you
Skip outside a blockchain project: specialised infrastructure, with no bridge to data or AI.
