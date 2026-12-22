# NVIDIA/cccl

> **CUDA C++ libraries** bringing together Thrust, CUB and libcudacxx, for GPU kernel developers.

## The problem
Hand-writing reductions, sorts and atomics on GPU is difficult and a source of bugs.

## What it actually does
Thrust offers high-level parallel algorithms, CUB low-level primitives, libcudacxx the standard library for host and GPU.
Everything is header-only, also included in the CUDA Toolkit.
Python bindings exist according to the architecture.

## How it is wired
```mermaid
flowchart TD
  A["Application"] --> T["thrust"]
  A --> C["cub"]
  A --> L["libcudacxx"]
  P["python"] --> L
  M["CMakeLists.txt"] --> T
  M --> C
```

## Trying it
```bash
conda config --add channels conda-forge
conda install cccl
git clone https://github.com/NVIDIA/cccl.git
nvcc -Icccl/thrust -Icccl/libcudacxx/include -Icccl/cub main.cu -o main
```

## Cost and gotchas
NVIDIA GPU and CUDA Toolkit required; CCCL is never compatible with a toolkit newer than itself.
The ABI of `thrust::` and `cub::` can break without notice.

## What it is not
It is not a deep learning framework.
No support for other vendors' GPUs is described.

## Alternatives
- cuCollections: GPU hash tables, complementary.
- NVBench: for benchmarking.

## For you
Watch it: indispensable if you write CUDA kernels, invisible otherwise since the frameworks pull it in for you.
