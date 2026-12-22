# argotorg/solidity

> **Compiler for the** Solidity smart contract language, for Ethereum developers.

## The problem
Writing directly in EVM bytecode is impractical and risky.

## What it actually does
Compiles a typed language to the EVM, with analysis, Yul generation and optimisation.
Offers a `solc` command line and a wasm version.
Includes formal verification and a large test suite.

## How it is wired
```mermaid
flowchart TD
  S["solc/"] --> CS["CompilerStack"]
  CS --> L["liblangutil/"]
  L --> A["libsolidity/analysis"]
  A --> G["libsolidity/codegen"]
  G --> Y["libyul/"]
  Y --> E["libevmasm/"]
```

## Trying it
No documented command: the README points to the documentation and to the Remix IDE.

## Cost and gotchas
Version 0.x with regular breaking changes; use the latest released one.
Deploying contracts costs network fees.

## What it is not
Not a wallet nor a test network.
Compiling without errors does not guarantee a contract's security.

## Alternatives
No alternative named in the README.

## For you
Skip: blockchain development, outside the data, AI and MLOps profile.
