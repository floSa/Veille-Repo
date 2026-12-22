# linera-io/linera-protocol

> Microchain blockchain **infrastructure** in Rust, with Wasm applications, for Web3 developers.

## The problem
A single chain queues up all transactions, which limits throughput and latency.

## What it actually does
Each wallet manages microchains that exchange messages with each other.
The crates range from key-value storage (`linera-views`) to the protocol (`linera-core`).
`linera-service` provides the CLI, the proxy and the servers; `linera-sdk` is used to write Wasm applications.
A local test network with a faucet is started from the CLI.

## How it is wired
```mermaid
flowchart TD
  V["linera-views"] --> E["linera-execution"]
  E --> C["linera-chain"]
  C --> O["linera-core"]
  O --> S["linera-service"]
  K["linera-sdk"] --> X["examples"]
  X --> E
```

## Trying it
```bash
export PATH="$PWD/target/debug:$PATH"
linera net up --with-faucet --faucet-port 8080
linera wallet init --faucet $FAUCET_URL
linera query-balance "$CHAIN1"
```
You must first compile the binaries and set the variables from the README.

## Cost and gotchas
Free, Apache-2.0. Heavy Rust compilation; prerequisites detailed in `INSTALL.md`.
586 open issues in the catalogue.

## What it is not
Not a user application.
The README publishes no throughput or latency measurements.

## Alternatives
None named in the README.

## For you
Blockchain with no use in a data or AI pipeline: skip it unless you have an explicit Web3 assignment.
