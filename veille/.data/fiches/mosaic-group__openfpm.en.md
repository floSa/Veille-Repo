# mosaic-group/openfpm

> **C++ library for parallel particle simulations on CPU and GPU, for researchers.**

## The problem
Writing distributed particle code requires handling communications, neighbourhoods and meshes.
It takes a long time to redo for each model.

## What it actually does
Distributed structures, cell lists and Verlet lists, sparse grids.
DC-PSE and SPH operators, particle-mesh interpolations.
CUDA, HIP, OpenMP and alpaka backends; bindings with PETSc and Eigen.

## How it is wired
```mermaid
flowchart TD
  SCR["script"] --> CM["CMakeLists.txt"]
  MOD["cmake_modules"] --> CM
  CM --> VEC["example/Vector"]
  CM --> GRID["example/Grid"]
  CM --> SP["example/SparseGrid"]
  VC["example/VCluster"] --> VEC
  GRID --> NUM["example/Numerics"]
```

## Trying it
No command documented in the README; compilation is described on the project site.

## Cost and gotchas
C++ compilation with heavy dependencies; GPU useful but not mandatory. macOS, Linux and WSL.

## What it is not
It is not a turnkey solver.
You have to write your simulation in C++.

## Alternatives
None cited in the README.

## For you
Skip it unless you do scientific computing: no direct link with machine learning or MLOps.
