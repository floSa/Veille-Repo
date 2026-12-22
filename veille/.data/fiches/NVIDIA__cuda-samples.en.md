# NVIDIA/cuda-samples

> **Official samples** illustrating the features of the CUDA Toolkit, for GPU developers.

## The problem
The CUDA documentation alone does not show how to assemble kernels, memory and libraries.
Without runnable samples, each feature is discovered by trial and error.

## What it actually does
C++ samples organized from introduction to libraries, performance, libNVVM and CUDA Tile.
Python samples centered on cuda.core, with PyTorch and TensorFlow interoperability.
CMake build for Linux, Windows, Tegra and QNX.
Targets CUDA Toolkit 13.4.

## How it is wired
```mermaid
flowchart TD
  BS["CMake Build System"] --> CPP["cpp : 0 à 9"]
  TC["cmake/toolchains"] --> PF["8_Platform_Specific"]
  BS --> OUT["build/bin"]
  PY["python"] --> CC["cuda.core"]
  CPP --> DEP["Dépendances tierces"]
  RT["run_tests.py"] --> OUT
```

## Trying it
```bash
git clone https://github.com/NVIDIA/cuda-samples.git
cd cuda-samples
mkdir build && cd build
cmake ..
make -j$(nproc)
```

## Cost and gotchas
NVIDIA GPU and CUDA Toolkit mandatory, CMake 3.20 or later; compiling for all architectures takes a long time.
Some samples require FreeImage, Vulkan, MPI or other dependencies.

## What it is not
Neither a CUDA validation suite nor a performance benchmark, says the README.
The Python samples are not built by CMake.

## Alternatives
None named in the README.

## For you
Watch it as a reference to open when you write a kernel or a PyTorch interop, nothing to adopt as a tool.
