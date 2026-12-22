# Xilinx/Vitis_Accel_Examples

> **Acceleration examples** on Alveo cards with the Vitis tools, for FPGA developers.

## The problem
Writing host code and hardware kernels without a reference model is difficult.

## What it actually does
Offers small working examples: XRT API, memory and transfer performance, RTL and HLS kernels, multiple cards.
Each example pairs a C++ host with a kernel.
The Makefiles are generated from `description.json`.

## How it is wired
```mermaid
flowchart TD
  HX["host_xrt"] --> H["host.cpp"]
  PF["performance"] --> H
  H --> V["vadd.cpp"]
  H --> X["xcl2.cpp"]
  DJ["description.json"] --> MG["makegen.py"]
  MG --> MK["Makefile"]
```

## Trying it
```bash
export VPPDISABLEDRC=--drc.disable=IP-LOCK-01
```
This command only suppresses a warning; no build command is in the README.

## Cost and gotchas
Requires the Vitis tools and an Alveo card. Assumes the HLS tutorials have already been followed.

## What it is not
Not a beginner tutorial nor an acceleration library. No ready-to-use AI model.

## Alternatives
- Vitis HLS Introductory Examples: to follow first.
- Vitis Tutorials: for the basics of the tools.

## For you
Skip it: unless you have to accelerate inference on Alveo FPGAs, the GPU remains more direct.
