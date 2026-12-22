# RaoFoundation/subtensor

> **Monorepo of the Bittensor blockchain, with Python SDK, command line and documentation.**

## The problem
A network that pays for AI contributions needs a consensus, registration and payment layer.

## What it actually does
Contains the Substrate chain (staking, subnets, emissions), an EVM and wasm contracts. The Python SDK and `btcli` are generated from the runtime metadata, as are the documentation references. CI applies each change to a copy of the real state.

## How it is wired
```mermaid
flowchart TD
  ND["node/src"] --> RT["runtime/src"]
  RT --> PS["pallets/subtensor"]
  RT --> PC["precompiles/src"]
  RT --> SDK["sdk/python"]
  CR["sdk/bittensor-core"] --> SDK
  SDK --> DC["docs/"]
  DC --> WB["website/apps"]
```

## Trying it
```bash
docker run --rm --name local_chain \
  -p 9944:9944 -p 9945:9945 \
  ghcr.io/raofoundation/subtensor-localnet:devnet
```

## Cost and gotchas
The local chain is free; on the real network, operations commit TAO tokens. Building from source requires the Rust toolchain.

## What it is not
The AI computation does not happen here: it takes place off-chain in the subnets. It is not an inference platform.

## Alternatives
None cited in the README.

## For you
Skip unless you have a crypto project: the link with AI is economic, not technical.
