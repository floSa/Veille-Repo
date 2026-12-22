# paritytech/polkadot-sdk

> **Rust kit** for building blockchains and parachains connected to the Polkadot network, aimed at developers.

## The problem
Writing an interoperable blockchain means redoing consensus, networking, runtime and cross-chain messaging.
The building blocks were previously spread across three separate repositories.

## What it actually does
Monorepo gathering Substrate (primitives, pallets, client), Polkadot (node, runtime, XCM), Cumulus (parachains) and the bridges.
Runtimes compile to WASM, with a PolkaVM target on RISC-V.
Templates in `templates/` and an `umbrella/` umbrella crate ease reuse.
A stable version is published every three months, maintained for one year.

## How it is wired
```mermaid
flowchart TD
  SP["substrate/primitives"] --> SF["substrate/frame : pallets"]
  SP --> SC["substrate/client"]
  SF --> PR["polkadot/runtime"]
  SC --> PN["polkadot/node"]
  PR --> XC["polkadot/xcm"]
  XC --> CP["cumulus/parachains"]
  TP["templates/"] --> SF
```

## Trying it
```bash
curl --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/paritytech/polkadot-sdk/master/scripts/getting-started.sh | bash
```

## Cost and gotchas
Rust toolchain and system dependencies to install, then compilation of a large monorepo.
Polkadot's actual runtime is not here but in `fellowship/runtimes`.

## What it is not
It is not a wallet or a turnkey node for end users.
The licence is not recognised by the catalogue: check it file by file before reuse.

## Alternatives
None named in the README.

## For you
Skip, as this is blockchain infrastructure in Rust unrelated to data, AI or MLOps work.
