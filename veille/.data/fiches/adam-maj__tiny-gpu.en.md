# adam-maj/tiny-gpu

> **Minimal GPU in Verilog, to understand parallel hardware from the inside.**

## The problem
The details of modern GPUs are proprietary and the open implementations too complex to learn from.

## What it actually does
Fewer than 15 documented files: dispatcher, cores, memory controllers, 11-instruction ISA, matrix addition and multiplication kernels, simulation with traces.

## How it is wired
```mermaid
flowchart TD
  GPU["gpu.sv"] --> DCR["dcr.sv"]
  GPU --> DSP["dispatch.sv"]
  GPU --> CTL["controller.sv"]
  DSP --> CO["core.sv"]
  CO --> SCH["scheduler.sv"]
  CO --> ALU["alu.sv"]
  CO --> LSU["lsu.sv"]
```

## Trying it
```bash
brew install icarus-verilog
pip3 install cocotb
make test_matadd
make test_matmul
```

## Cost and gotchas
Free. You also need `sv2v` and a `build` folder. Without a licence, reuse is not allowed by default.

## What it is not
Not a usable GPU: 8 bits, cache in progress, no branch divergence or pipelining.

## Alternatives
- Miaow and VeriGPU: more complete, hence harder to read.

## For you
An instructive read to understand SIMD and memory cost before optimising training or inference.
