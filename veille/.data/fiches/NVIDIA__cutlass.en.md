# NVIDIA/cutlass

> **CUDA and Python abstractions for writing matrix multiplications**, aimed at GPU kernel developers.

## The problem
Hand-writing a high-performance GEMM forces you to manage tiling, data movement and instructions specific to each architecture.

## What it actually does
Header-only C++ library: GEMM, implicit convolution and epilogues, on top of CuTe which describes the layout of tensors and threads.
CuTe DSL, in public beta, writes these kernels in Python with faster compilation.
Version 4.8 adds initial support for Rubin.

## How it is wired
```mermaid
flowchart TD
  CUTE["include/cute"] --> CORE["include/cutlass"]
  BS["CMake"] --> CORE
  CORE --> EX["examples"]
  CORE --> PY["python"]
  CORE --> PROF["tools/profiler"]
  CORE --> TESTS["test"]
```

## Trying it
```bash
export CUDACXX=${CUDA_INSTALL_PATH}/bin/nvcc
mkdir build && cd build
cmake .. -DCUTLASS_NVCC_ARCHS=80
make test_unit -j
```

## Cost and gotchas
NVIDIA GPU (Volta or later), CUDA 11.4 minimum, C++17. CUTLASS 3.x builds are reported broken on Windows.
4.8 lists compacted instructions that produce wrong results on some targets: read the known issues.

## What it is not
It is not an inference engine: you write your own kernels.
Kernels compiled for `sm100a` do not run on RTX 50 cards.

## Alternatives
No alternative named in the README.

## For you
Watch it: essential if you write custom attention or GEMM kernels, useless if PyTorch is enough for you.
