# davidlattimore/wild

> Linker written in Rust, aiming at fast development iterations.

## The problem
Linking dominates the rebuild time of large projects.

## What it actually does
Replaces the linker; the binary delegates to the `libwild` library.
Incremental linking is planned but not done yet.
`linker-diff` compares outputs with those of other linkers; benchmarks on ELF, Wasm and Mach-O.

## How it is wired
```mermaid
flowchart TD
  W["wild/src/main.rs"] --> LW["libwild"]
  LW --> LU["linker-utils"]
  LW --> LL["linker-layout"]
  WT["wild/tests"] --> W
  LD["linker-diff"] --> LU
  BM["benchmarks/runner"] --> W
```

## Trying it
```bash
cargo binstall wild-linker
brew install wild-linker/wild/wild
cargo install --locked wild-linker
```

## Cost and gotchas
Free, Apache-2.0. Building from source requires the Rust toolchain.

## What it is not
Not incremental yet.
Not a compiler; linker script support is documented separately.

## Alternatives
No alternative repository named in the README.

## For you
Watch it: interesting if you compile heavy Rust or C++ extensions, otherwise no effect.
