# ROCm/composable_kernel

> HIP C++ library of compute kernels for machine learning on AMD GPUs.

## The problem
Writing fast, portable kernels for training operators across several architectures is very costly.

## What it actually does
A programming model based on tiles and tensor coordinate transformation.
Four layers, from template operators up to a client API.
Provides a profiler, examples, tests and use as a precompiled library.

## How it is wired
```mermaid
flowchart TD
  CK["include/ck"] --> LIB["library/src"]
  CKT["include/ck_tile"] --> TE["tile_engine/ops"]
  DISP["dispatcher/codegen"] --> TE
  LIB --> CE["client_example"]
  LIB --> PR["profiler/src"]
  LIB --> TS["test"]
```

## Trying it
```bash
DOCKER_BUILDKIT=1 docker build -t ck:latest -f Dockerfile .
cmake -D CMAKE_PREFIX_PATH=/opt/rocm -D CMAKE_CXX_COMPILER=/opt/rocm/bin/hipcc -D CMAKE_BUILD_TYPE=Release -D GPU_TARGETS="gfx908;gfx90a" ..
make -j"$(nproc)"
```

## Cost and gotchas
Long compilation, about 2 GB of RAM per thread; the README states MIT but GitHub does not identify it. Always set `GPU_TARGETS`.

## What it is not
It is not a training framework, and the examples given target the ROCm ecosystem, not CUDA.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it if you deploy on AMD GPUs or profile operators; otherwise you will only benefit from it through the frameworks.
