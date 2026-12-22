# gagliardetto/solana-go

> **Go SDK** for talking to Solana over JSON-RPC and WebSocket, for blockchain developers.

## The problem
Building, signing and tracking Solana transactions by hand is verbose and fragile.

## What it actually does
It covers the RPC API and WebSocket subscriptions, builds and signs transactions.
It provides clients for some programs (system, SPL token, Metaplex) and Borsh decoding.
It supports the V1 transaction format (SIMD-0385); a v2 branch is a release candidate.

## How it is wired
```mermaid
flowchart TD
  K["keys.go"] --> TX["message.go transactions"]
  B["base58"] --> K
  P["programs/token"] --> TX
  TX --> R["rpc/client.go"]
  R --> W["rpc/ws"]
  R --> C["confirmation"]
  C --> S["sendAndConfirmTransaction"]
```

## Trying it
```bash
go get github.com/gagliardetto/solana-go@latest
```

## Cost and gotchas
Go 1.25 minimum and an RPC provider, often rate limited. Unaudited code, APIs subject to change; the examples handle private keys.

## What it is not
Not a framework for writing on-chain programs. Coverage of native and SPL programs remains partial.

## Alternatives
- anchor-go: preferable as a complement for generating clients for Anchor programs.

## For you
Skip it: Go and blockchain, no overlap with a data or MLOps profile.
