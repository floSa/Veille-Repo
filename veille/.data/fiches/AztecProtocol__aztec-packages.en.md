# AztecProtocol/aztec-packages

> **Monorepo** of the Aztec protocol: prover, Noir circuits and Ethereum contracts for blockchain developers.

## The problem
Running confidential transactions on Ethereum requires zero-knowledge proofs and contracts able to verify them. Building that chain yourself is very heavy.

## What it actually does
`barretenberg` is the prover and hosts the Aztec virtual machine. `l1-contracts` holds the Solidity contracts that process the rollups. `noir-projects` groups the protocol's circuits. The node, client and documentation live in the `labs` submodule.

## How it is wired
```mermaid
flowchart TD
  noir["noir-projects : circuits Noir"] --> bb["barretenberg/cpp : prouveur"]
  avm["avm-transpiler"] --> bb
  bb --> l1["l1-contracts : Solidity"]
  bb --> bbts["barretenberg/ts"]
  boot["bootstrap.sh, ci.sh"] --> noir
```

## Trying it
No command documented in the README. The packages are published on npm under `@aztec-foundation` and in GitHub releases.

## Cost and gotchas
Apache-2.0 license. The README details neither installation nor build requirements; it refers to CI.md.

## What it is not
It is not a starter kit for writing an Aztec application: for that, the README refers to the `labs` repository.

## Alternatives
None named in the README.

## For you
Skip it unless you have a zero-knowledge proof project: nothing here touches data or MLOps.
