# alloy-rs/alloy

> **Rust library** connecting applications to Ethereum-compatible blockchains.

## The problem
Talking to an Ethereum node, typing the responses and signing requires a full stack.

## What it actually does
HTTP, WebSocket and IPC providers, contracts, RPC types and local, hardware or cloud signers.
Split into many crates that can be enabled by features.
A rewrite of `ethers-rs`.

## How it is wired
```mermaid
flowchart TD
  PROV["crates/provider"] --> RTE["rpc-types-eth"]
  PROV --> CONS["crates/consensus"]
  RTE --> CONS
  CONS --> EIPS["crates/eips"]
  CARGO["Cargo.toml workspace"] --> PROV
```

## Trying it
```bash
cargo add alloy
cargo add alloy --features full
```

## Cost and gotchas
Rust and Cargo required, as well as an RPC endpoint.
`full` does not include everything: ENS, cloud signers and node bindings still have to be enabled.

## What it is not
It is not an Ethereum node or a wallet.
`no_std` is not targeted for most crates.

## Alternatives
gakonst/ethers-rs: the old library, if you maintain existing code.

## For you
Skip, since blockchain in Rust is outside your data and MLOps field.
