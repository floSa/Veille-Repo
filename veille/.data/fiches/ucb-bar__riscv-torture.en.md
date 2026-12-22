# ucb-bar/riscv-torture

> **A random test generator** for RISC-V to verify a processor against the Spike simulator.

## The problem
Hand-written tests poorly cover a processor's instruction sequences.

## What it actually does
`generator` mixes hand-written sequences with random register allocation.
`testrun` compares a simulator's signature to Spike's and isolates the faulty segment.
`overnight` repeats the campaign for a given duration.

## How it is wired
```mermaid
flowchart TD
  A["config/default.config"] --> B["generator main.scala"]
  B --> C["Prog.scala et InstSeq.scala"]
  C --> D["HWRegPool.scala"]
  D --> E["output/Makefile"]
  E --> F["testrun main.scala"]
  G["overnight main.scala"] --> F
```

## Trying it
```bash
git submodule update --init
make igentest
./sbt generator/run
```

## Cost and gotchas
Scala, sbt and the RISC-V toolchain with Spike required; RTL torture testing is limited by Scala's process library.

## What it is not
It is neither a formal proof nor measured coverage.

## Alternatives
None named in the README.

## For you
Skip unless you do hardware verification, outside the data field.
