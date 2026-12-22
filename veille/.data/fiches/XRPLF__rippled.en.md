# XRPLF/rippled

> **Server of the XRP Ledger**, a distributed ledger with Byzantine fault tolerant consensus.

## The problem
Settling transactions without a central operator requires a network of nodes that agree with each other.

## What it actually does
`xrpld` takes part in the network, validates and records transactions, with several modes depending on the configuration.
Built-in features: escrow, payment channels, decentralised exchange.
Written mostly in C++.

## How it is wired
```mermaid
flowchart TD
  srv["src/xrpld"] --> lib["src/libxrpl"]
  lib --> inc["include/xrpl"]
  test["src/test"] --> srv
  cmake["CMakeLists.txt"] --> conan["conanfile.py"]
  srv --> pkg["package"]
  pkg --> cfg["cfg/xrpld-example.cfg"]
```

## Trying it
No command documented in the README: see `BUILD.md`.

## Cost and gotchas
Free software under ISC; running a node costs hardware and maintenance.

## What it is not
It is not a wallet nor an API server: the README points to Clio for the latter.
The throughput figures quoted are the project's own.

## Alternatives
Clio: API and full history server for the same ledger.

## For you
Skip it: cryptoasset infrastructure, outside the data and AI scope.
