# riscv-software-src/riscv-isa-sim

> **Spike, the reference functional simulator of RISC-V cores, for architects and developers.**

## The problem
Testing code or a new RISC-V instruction without hardware is otherwise impossible.

## What it actually does
It models one or more harts with many extensions, including vectors.
It offers interactive debugging and a link with OpenOCD and gdb.
Each instruction is described in a file.

## How it is wired
```mermaid
flowchart TD
  SPK["spike_main/spike.cc"] --> RV["riscv"]
  RV --> INS["riscv/insns"]
  INS --> SF["softfloat"]
  SPK --> FE["fesvr"]
  RV --> CX["customext"]
  CI["ci-tests"] --> SPK
```

## Trying it
```bash
git submodule update --init --recursive
mkdir build
cd build
../configure --prefix=$RISCV
make
spike pk hello
```

## Cost and gotchas
You need the riscv-gnu-toolchain, riscv-pk and device-tree-compiler.

## What it is not
Not a cycle-accurate simulator: the model is functional. The internal C++ interface is not stable.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you work on RISC-V hardware, as it is not a data tool.
