# kaspanet/rusty-kaspa

> **Kaspa full node** in Rust, with libraries, command-line wallet and WASM SDK.

## The problem
Taking part in the Kaspa network requires a node able to keep up with ten blocks per second.

## What it actually does
The `kaspad` binary launches a daemon that orchestrates the P2P flows and consensus.
Data goes through consensus, `txscript` and the database, then is exposed over gRPC and wRPC.
It replaces the Go node and provides a CLI, a wallet and a simulator, Simpa.

## How it is wired
```mermaid
flowchart TD
  kaspad["kaspad"] --> daemon["daemon/src"]
  daemon --> protocol["protocol/flows et p2p"]
  daemon --> rpc["rpc/grpc et wrpc"]
  protocol --> cons["consensus/src"]
  cons --> db["database/src"]
  rpc --> wallet["wallet/core"]
  cli["cli/src"] --> rpc
```

## Trying it
```bash
git clone https://github.com/kaspanet/rusty-kaspa
cd rusty-kaspa
cargo run --release --bin kaspad -- --utxoindex
cargo run --release --bin kaspad -- --testnet
```

## Cost and gotchas
Compilation with Rust, clang and Protobuf; memory and disk requirements are not documented in the excerpt.
The Windows setup with LLVM is delicate. The Stratum bridge is in beta.

## What it is not
It is not mining software.
WASM development builds are not for production.

## Alternatives
None named as a repository; the Go node is only mentioned as a predecessor.

## For you
Skip, as it is blockchain infrastructure unrelated to data or AI.
