# rui314/mold

> **Unix linker** replacing existing linkers to speed up C, C++ and Rust builds.

## The problem
On large binaries, linking dominates every edit, compile and test cycle.

## What it actually does
Links object files by exploiting parallelism, for ELF and Mach-O according to the code.
Supports many architectures, including x86-64 and ARM.
Enabled with `-fuse-ld=mold`, through Cargo configuration, or by prefixing the command with `mold -run`.
The author measures a gain over lld and wild on his own benchmarks.

## How it is wired
```mermaid
flowchart TD
  CLI["cli/main.rs"] --> ECMD["elf/cmdline.rs"]
  COM["common"] --> ECTX["elf/context.rs"]
  ECMD --> ECTX
  ECTX --> ECH["elf/chunks"]
  ECH --> EAR["elf/arch"]
  CLI --> MCH["macho/chunks"]
  TST["tests"] --> CLI
```

## Trying it
```bash
git clone https://github.com/rui314/mold.git
cd mold
cargo build --release
mold -run make
```

## Cost and gotchas
Free, MIT. Compiling requires Rust 1.95 or higher, Git and a C compiler; Linux binaries exist. `mold -run` only works on Linux and FreeBSD.

## What it is not
Not a compiler: it only speeds up the linking phase.
Little gain on small programs.

## Alternatives
- LLVM lld: already present in LLVM toolchains.
- wild: another fast linker compared in the README.

## For you
Worth watching, as it is only useful if you compile native extensions or large projects in CI; for pure Python, not relevant.
