# IntersectMBO/cardano-api

> **Haskell library** to build, sign and query on the Cardano blockchain.

## The problem
The ledger, consensus and network libraries are complex to use directly.

## What it actually does
`Cardano.Api` facade: transactions, keys, addresses, node queries, CBOR, JSON and bech32 conversions.
Includes a gRPC client (`cardano-rpc`) and a WebAssembly version (`cardano-wasm`).

## How it is wired
```mermaid
flowchart TD
  C["cabal.project"] --> A["cardano-api/src"]
  R["cardano-rpc/src"] --> A
  W["cardano-wasm/src-lib"] --> A
  J["cardano-wasm/lib-wrapper"] --> W
  P["cardano-rpc/proto"] --> R
```

## Trying it
```bash
git clone https://github.com/IntersectMBO/cardano-api
cd cardano-api
nix develop
cabal update
cabal build all --enable-tests
```

## Cost and gotchas
Long first build; without Nix you need GHC, Cabal and Cardano C libraries.
Published on CHaP, not on Hackage.

## What it is not
Not a Cardano node.
`Cardano.Api.Experimental` is still evolving.

## Alternatives
Not documented.

## For you
Skip: blockchain development in Haskell, outside your field.
