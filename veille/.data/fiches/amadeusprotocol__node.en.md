# amadeusprotocol/node

> **Node of the Amadeus blockchain**, written in Elixir, for operators and contract developers.

## The problem
Taking part in this network or testing contracts on it means running a node.

## What it actually does
Builds an `amadeusd` binary through a container, launches a local testnet with an RPC API, deploys example RISC-V contracts and provides a bridge to the EVM. The README details system tuning (UDP, limits, systemd service).

## How it is wired
```mermaid
flowchart TD
  df["ex/build.Dockerfile"] --> sh["ex/build.sh"]
  sh --> lib["ex/lib"]
  nat["ex/native"] --> lib
  contr["contract_samples/riscv"] --> lib
  lib --> rel["bridge/relayer"]
  rel --> evm["bridge/evm"]
```

## Trying it
```bash
podman build --tag erlang_builder -f build.Dockerfile
./build.sh
TESTNET=true WORKFOLDER=/tmp/testnet HTTP_IPV4=127.0.0.1 HTTP_PORT=80  ./amadeusd
```

## Cost and gotchas
Heavy system tuning, running the service as root is advised. The README's testnet disables Chrome's web security: isolate it.

## What it is not
Not a stable product: an experimental research project, without warranty, forbidden to countries and persons under sanctions.

## Alternatives
None named in the README.

## For you
Skip: a blockchain with no licence, and the testnet instructions are risky.
