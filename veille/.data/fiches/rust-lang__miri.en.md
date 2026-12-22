# rust-lang/miri

> **Undefined behavior detector** that interprets Rust code and its tests.

## The problem
A faulty `unsafe` block can pass every test and break later.

## What it actually does
Detects out-of-bounds accesses, uninitialized memory, data races and leaks.
Experimentally checks the aliasing rules (Stacked and Tree Borrows).
Can emulate other targets, including big-endian architectures.
Explores several executions through seeds.

## How it is wired
```mermaid
flowchart TD
  CG["cargo-miri"] --> BIN["src/bin/miri.rs"]
  BIN --> EV["src/eval.rs"]
  EV --> SH["src/shims"]
  EV --> CC["src/concurrency"]
  EV --> BT["src/borrow_tracker"]
  T["tests/fail"] --> BIN
```

## Trying it
```bash
rustup +nightly component add miri
cargo miri test
cargo miri run
```

## Cost and gotchas
Free (Apache-2.0). Rust nightly toolchain required. Execution is interpreted and slow; networking and most FFI calls are not supported.

## What it is not
It is not a proof of correctness: it only judges the executions tested.
It is not a security sandbox, and its randomness is unfit for cryptography.

## Alternatives
- loom: specialized in complex atomic code.

## For you
Worth watching: essential if you write Rust extensions with `unsafe`, not relevant for pure Python.
