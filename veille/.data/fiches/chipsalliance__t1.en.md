# chipsalliance/t1

> **Chisel generator for a lane-based RISC-V vector processor, for chip designers.**

## The problem
Exploring a high-performance vector core requires tuning widths, memories and units, then verifying conformance.

## What it actually does
Generates a configurable Zve32f or Zve32x vector unit, with chaining and SRAM registers. The Verilator or VCS emulator is compared against Spike by differential testing. The supplied Rocket scalar core is not officially supported; programs are bare-metal.

## How it is wired
```mermaid
flowchart TD
  DEPS["dependencies"] --> T1["t1/src"]
  ROCKET["rocketv/src"] --> TILE["T1RocketTile.scala"]
  T1 --> TILE
  ELAB["elaborator/src"] --> TILE
  TILE --> EMU["t1emu TestBench"]
  EMU --> DIFF["difftest"]
  TESTS["tests"] --> EMU
```

## Trying it
```bash
nix build .#t1.elaborator
nix develop -c t1-helper run -i t1emu -c blastoise -e vcs-emu intrinsic.linear_normalization
make list-configs
```

## Cost and gotchas
Nix with flakes is the main build system. The VCS emulator variant requires a commercial tool license; Verilator is the other route.

## What it is not
It is not an available chip or an accelerator usable from Python. No operating system and no cache coherence.

## Alternatives
None named in the README.

## For you
Skip it, since this is hardware design: interesting for understanding vector computing, with no use in MLOps.
