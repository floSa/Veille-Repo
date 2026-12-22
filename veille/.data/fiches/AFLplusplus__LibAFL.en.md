# AFLplusplus/LibAFL

> **Rust building blocks** to assemble a custom fuzzer, for software security engineers.

## The problem
A ready-made fuzzer is hard to customise as soon as the target or the input format is unusual.
Writing one from scratch is long.

## What it actually does
The `libafl` crate provides the replaceable components (inputs, scheduling, LLMP communication between cores and machines).
Instrumentation comes from SanitizerCoverage, Frida, QEMU or TinyInst.
Complete examples are in `fuzzers/`, run with `just`.
A `no_std` mode targets embedded targets.

## How it is wired
```mermaid
flowchart TD
  T["crates/libafl_targets"] --> A["crates/libafl"]
  Q["crates/libafl_qemu"] --> A
  L["crates/libafl_libfuzzer"] --> T
  F["fuzzers/inprocess"] --> A
  G["fuzzers/binary_only"] --> Q
  I["bindings/pylibafl"] --> A
```

## Trying it
```bash
rustup update stable
git clone https://github.com/AFLplusplus/LibAFL
cargo build --release
just run
```

## Cost and gotchas
A recent Rust, LLVM/clang (15 to 18.1.3 according to the README) and `just` are required.
The licence is not identified by GitHub: read it before any use.

## What it is not
It is not a turnkey fuzzer like a binary to launch: you write Rust.
The documentation book is flagged as in progress.

## Alternatives
None named in the README.

## For you
Watch it if you need to test the robustness of a native data parser; otherwise the Rust entry ticket is not justified.
