# ucb-bar/riscv-sodor

> **Small educational RISC-V processors** written in Chisel, for computer architecture students.

## The problem
Understanding a pipeline on an industrial core is discouraging. Short, comparable implementations are lacking.

## What it actually does
RV32I cores with 1, 2, 3 and 5 stages, plus a microcoded version, connected to a scratchpad memory and to JTAG or TSI debugging. Integrated into the Chipyard generator and simulated with Verilator.

## How it is wired
```mermaid
flowchart TD
  CO["common/consts.scala"] --> C1["rv32_1stage/core.scala"]
  CO --> C5["rv32_5stage/core.scala"]
  C1 --> TI["sodor_tile.scala"]
  C5 --> TI
  TI --> ME["memory.scala"]
  TI --> DB["debug.scala"]
  SC["SodorConfigs.scala"] --> TI
```

## Trying it
```bash
cd emulator/rv32_1stage
make generated-src/Top.v
```

## Cost and gotchas
Free, but the repository does not run on its own: you must install Chipyard. Some documents in `doc/` are dated.

## What it is not
Neither a production processor nor a core with virtual memory: only machine mode is implemented. The old standalone version is no longer maintained.

## Alternatives
None compared in the README.

## For you
Skip unless curious about hardware: this is processor architecture teaching, far from MLOps.
