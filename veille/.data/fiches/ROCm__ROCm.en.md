# ROCm/ROCm

> **Umbrella repository of AMD's GPU compute stack**, now archived in favor of TheRock.

## The problem
Computing on AMD GPUs requires drivers, compilers, libraries and tools at consistent versions.

## What it actually does
Gathers the component manifest (`default.xml`), build scripts and documentation sources.
The ROCm stack covers HIP, OpenMP, OpenCL, math libraries, communication and profiling.
It integrates with PyTorch, TensorFlow and JAX.

## How it is wired
```mermaid
flowchart TD
  XML["default.xml"] --> AZ["Azure DevOps Pipelines"]
  AZ --> BLD["tools/rocm-build"]
  BLD --> CM["CMake Modules"]
  AZ --> TAG["tools/autotag"]
  TAG --> LOG["CHANGELOG.md"]
  DOCS["docs"] --> SPH["Sphinx Build"]
```

## Trying it
No command documented in the README: it points to the ROCm installation guide and the PyTorch and JAX pages.

## Cost and gotchas
Free (MIT). A compatible AMD GPU is needed. This repository should no longer be used for issues or discussions.

## What it is not
It is not the stack's code: that is spread across other repositories.
It is no longer the active entry point.

## Alternatives
- ROCm/TheRock: the successor designated by the README.

## For you
Skip this repository because it is archived; if you have an AMD GPU, follow ROCm/TheRock and the documentation.
