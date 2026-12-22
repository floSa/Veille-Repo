# ElementsProject/lightning

> **C implementation** of the Lightning Network protocol, to run your own Bitcoin node.

## The problem
Paying in bitcoin on the main chain is slow to confirm for small amounts.
You need a Lightning node compliant with the specification to open channels and pay off-chain.

## What it actually does
The `lightningd` daemon manages channels, funds and invoices alongside a synced `bitcoind`.
It exposes a JSON-RPC 2.0 over a Unix socket, used by `lightning-cli` or a Python client.
Plugins add features; `msggen` generates clients and schemas from `doc/schemas`.
In production on mainnet since 2018, according to the README.

## How it is wired
```mermaid
flowchart TD
  LD["lightningd"] --> CD["connectd"]
  LD --> WA["wallet"]
  LD --> BT["bitcoin"]
  LD --> CO["common"]
  CD --> WI["wire"]
  LD --> PL["plugins"]
  MG["contrib msggen"] --> PY["contrib pyln-client"]
  PY --> LD
```

## Trying it
```bash
. contrib/startup_regtest.sh
lightningd --network=bitcoin --log-level=debug
lightning-cli newaddr
lightning-cli listfunds
```

## Cost and gotchas
Linux or macOS, and a fully synced `bitcoind` 25.0 or later. Real bitcoins are committed to channels.
A pruned `bitcoind` that deletes unread blocks stalls the node; losing the password of an encrypted `hsm_secret` means losing the funds.

## What it is not
Not a consumer wallet or a hosted service.
Encrypting the `hsm_secret` does not lock the funds while the daemon is running.

## Alternatives
No competing project named in the README.

## For you
Skip for a data / AI / MLOps profile: it is Bitcoin payment infrastructure, useful only if you run a node.
