# WebAssembly/wasi-crypto

> **Specification of cryptography APIs for WebAssembly outside the browser (WASI).**

## The problem
WebAssembly modules have no standard access to the host's cryptographic primitives.

## What it actually does
Defines the common, symmetric, signature and key exchange interfaces.
WASI Preview 1 (WITX 0.10) is stable; the WIT API targeting WASI 0.2 is still evolving.
Third-party implementations exist (Wasmedge, Wasmtime adapter).

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> G["HighLevelGoals.md"]
  R --> S["design/security.md"]
  W["wit/world.wit"] --> C["crypto_common.wit"]
  W --> SY["crypto_symmetric.wit"]
  W --> SI["crypto_signatures.wit"]
  M["witx-0.10/Makefile"] --> X["wasi_ephemeral_crypto.witx"]
```

## Trying it
No command documented: it is a specification.

## Cost and gotchas
Free; licence to be checked.
You need a runtime that implements it.

## What it is not
Not a ready-to-use encryption library.
The "production ready" mention only applies to the old Preview 1, not to the current WIT.

## Alternatives
None named in the README.

## For you
Skip: a low-level standard, relevant only if you deploy inference in WebAssembly with signing or encryption.
