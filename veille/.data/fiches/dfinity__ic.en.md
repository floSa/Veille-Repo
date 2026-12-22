# dfinity/ic

> Rust **code** of the Internet Computer blockchain network, for systems engineers and cryptographers.

## The problem
Checking what the network's nodes run requires access to the code and reproducible builds.

## What it actually does
Contains the replica in Rust (cryptography, registry, NNS governance), the node system images and a script that rebuilds and verifies proposed versions.

## How it is wired
```mermaid
flowchart TD
  B["MODULE.bazel"] --> CR["rs/crypto"]
  CR --> RG["rs/registry"]
  RG --> N["rs/nns"]
  B --> OS["ic-os components"]
  OS --> G["guestos et hostos"]
  CI["ci/"] --> P["publish/"]
```

## Trying it
```bash
./ci/container/build-ic.sh -b -c
```

## Cost and gotchas
x86-64, 16 GB of memory, 100 GB of disk, Ubuntu 22.04 and Podman. Some components have licences more restrictive than Apache 2.0.

## What it is not
Not the tool to develop applications: the canister SDK is recommended. External contributions are not open yet.

## Alternatives
not documented

## For you
Skip it: heavy blockchain infrastructure, unrelated to data or MLOps.
