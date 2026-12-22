# OpenXiangShan/XiangShan

> **An open source RISC-V processor** written in Chisel, for architecture research and silicon.

## The problem
High-performance cores are closed, which prevents studying and modifying a modern microarchitecture.
Verifying a chip requires heavy tooling.

## What it actually does
Generates in Verilog an SoC with an out-of-order core, L1 to L3 caches and AXI4 peripherals.
Simulates with Verilator and compares against the NEMU emulator via `difftest`.
The Kunminghu generation evolves on the `kunminghu-v2` and `kunminghu-v3` branches, the former being recommended.
`xspdb` allows step-by-step debugging from Python.

## How it is wired
```mermaid
flowchart TD
  top["top/Top.scala"] --> soc["system/SoC.scala"]
  soc --> ifu["frontend/IFU.scala"]
  ifu --> ren["backend/rename/Rename.scala"]
  ren --> rob["backend/rob/Rob.scala"]
  rob --> dc["DCacheWrapper.scala"]
  dc --> l2["huancun et coupledL2"]
  top --> diff["difftest"]
```

## Trying it
```bash
make init
make verilog
make emu CONFIG=MinimalConfig EMU_THREADS=2 -j10
./build/emu -b 0 -e 0 -i ./ready-to-run/coremark-2-iteration.bin --diff ./ready-to-run/riscv64-nemu-interpreter-so
```

## Cost and gotchas
Free, but requires `mill`, Verilator, environment variables pointing to NEMU and AM, and a strong machine to compile.
The v3 branch is unstable.

## What it is not
It is not a board or a chip to buy, nor an AI accelerator.
Getting started assumes hardware design skills.

## Alternatives
No alternative named in the README.

## For you
Watch out of curiosity for open hardware: nothing here directly serves model training or deployment.
