# ethereum-lists/chains

> **JSON registry of EVM networks**, for wallets, explorers and developers.

## The problem
Two networks sharing an identifier open the door to replay attacks.

## What it actually does
One file per chain in `_data/chains`: RPC, currency, explorers, parent chain.
Icons published on IPFS.
A Gradle processor validates each contribution; JSON aggregates are published on chainid.network.

## How it is wired
```mermaid
flowchart TD
  CH["_data/chains"] --> PR["processor/src"]
  IC["_data/icons"] --> PR
  MO["model/src"] --> PR
  SK["chainSchema.json"] --> SCK["schemaCheck.js"]
  SCK --> CH
```

## Trying it
```bash
./gradlew run
npx prettier --write _data/*/*.json
```

## Cost and gotchas
Free, MIT. Some RPC URLs require a key (Infura).
The listed RPCs are provided by third parties: do not trust them by default.

## What it is not
It is neither a node provider nor a guarantee of a network's legitimacy.

## Alternatives
No alternative named in the README.

## For you
Skip: a Web3 reference, useful only for multi-network on-chain data analysis.
