# SpinalHDL/VexiiRiscv

> **Configurable RISC-V core** in SpinalHDL that generates Verilog, for FPGA designers.

## The problem
A fixed open processor is either too big or too weak for its board.
You need to be able to tune pipeline, caches and MMU to the target.

## What it actually does
Successor to VexRiscv, it covers RV32/64 with extensions, in order, single or dual issue.
Branch prediction, caches and MMU are optional; it can boot Linux and Debian.
Simulation supports lockstep with Spike and pipeline visualisation with Konata.
The result is a `VexiiRiscv.v` file.

## How it is wired
```mermaid
flowchart TD
  A["build.sbt"] --> B["src/main générateur du cœur"]
  C["build.mill"] --> B
  D[".gitmodules"] --> B
  B --> E["src/test"]
  F["docker/Dockerfile"] --> G["run_docker.sh"]
  G --> B
  H["doc/litex"] --> B
```

## Trying it
```bash
docker build . -f docker/Dockerfile -t vexiiriscv --progress=plain
```

## Cost and gotchas
Free. The dependencies are in the Docker image; otherwise Scala and sbt are needed.
No FPGA board is supported: the pins have to be defined yourself.

## What it is not
It is not a finished product: the README announces work in progress.
Nor is it a SoC ready to flash onto a board.

## Alternatives
- SpinalHDL/VexRiscv: the predecessor, older.

## For you
Skip unless you have a hardware accelerator project, as this is processor design, far from day-to-day data and MLOps.
