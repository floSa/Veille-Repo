# kokkos/kokkos

> **C++ library** for writing a single parallel code, runnable on supercomputer CPUs and GPUs.

## The problem
Maintaining one version of the same compute kernel per hardware (CUDA, HIP, SYCL, OpenMP) is very expensive.

## What it actually does
Abstracts parallel execution and memory placement over several levels.
Backends: CUDA, HIP, SYCL, HPX, OpenMP and C++ threads.
Additional modules for algorithms, containers and SIMD.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> CORE["core/src"]
  DE["tpls/desul"] --> CORE
  MD["tpls/mdspan"] --> CORE
  CORE --> AL["algorithms/src"]
  CORE --> CT["containers/src"]
  CORE --> SI["simd/src"]
  CORE --> UT["core/unit_test"]
```

## Trying it
```bash
git clone --depth=2 --branch 5.1.0 https://github.com/kokkos/kokkos.git
spack install kokkos
```

## Cost and gotchas
C++20 compiler required, and a GPU to exploit the accelerated backends. Licence not identified by the catalogue.

## What it is not
It is not a machine learning library nor a Python interface.
Kernels have to be rewritten with its abstractions.

## Alternatives
None named in the README.

## For you
Watch it if you write portable GPU kernels in C++; in pure Python, you have no use for it.
