# paradigmxyz/reth

> Modular **Ethereum execution client** in Rust, for node operators and developers.

## The problem
Depending on a single client weakens the network, and RPC or indexing uses demand performance.

## What it actually does
Syncs the chain in stages, executes transactions, maintains the state trie and serves JSON-RPC.
Talks to a consensus client through the Engine API.
MDBX storage and static files; each crate is reusable.

## How it is wired
```mermaid
flowchart TD
  B["node/builder"] --> N["net/network"]
  N --> ST["stages"]
  ST --> P["storage/provider"]
  P --> DB["storage/db"]
  B --> R["rpc-builder"]
  R --> P
```

## Trying it
```bash
git clone https://github.com/paradigmxyz/reth
cd reth
cargo nextest run --workspace
```

## Cost and gotchas
Free; Rust 1.95 and, for all tests, Geth. A node requires substantial hardware, not quantified in the README.

## What it is not
Not a consensus client: you need one in addition.
Its internal formats are not hardened against malicious data; V1 storage support will be removed.

## Alternatives
not documented in the README apart from OP-Reth, moved to another repository.

## For you
Skip unless you have an on-chain indexing project: heavy blockchain infrastructure, outside classic data and AI.
