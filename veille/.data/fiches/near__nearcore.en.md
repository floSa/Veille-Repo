# near/nearcore

> **Reference node** of the NEAR blockchain protocol, for validators and protocol developers.

## The problem
Running or evolving the NEAR network requires a complete implementation of the protocol.
Without it, there is no validation or block processing.

## What it actually does
The `nearcore` folder assembles the `neard` binary from the chain, core and runtime crates.
Blocks arrive over the network, are processed by the chain and then executed by the runtime and its virtual machine.
Persistence is in `core/store`, with a JSON-RPC API.

## How it is wired
```mermaid
flowchart TD
  N["nearcore/src"] --> C["chain/client"]
  NET["chain/network"] --> C
  C --> CH["chain/chain"]
  CH --> RT["runtime/runtime"]
  RT --> VM["runtime/near-vm-runner"]
  CH --> S["core/store"]
```

## Trying it
No command documented in the README: see the validator documentation.

## Cost and gotchas
GPL-3.0 licence; a node requires substantial storage and memory, figures not documented here (inferred requirement).
Becoming a validator implies a stake, to be checked in the documentation.

## What it is not
It is not an SDK for writing contracts: those are in near-sdk-rs and near-sdk-js.

## Alternatives
- near/near-sdk-rs: to write contracts without touching the node.
- near/near-api-js: to connect from an application.

## For you
Skip it: blockchain infrastructure unrelated to data or AI.
