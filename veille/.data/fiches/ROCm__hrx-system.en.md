# ROCm/hrx-system

> Loom compiler, runtime and multi-model inference server for AMD CPU, GPU and NPU.

## The problem
Deploying models on AMD hardware depends on a heavy stack (LLVM, ROCm) that is hard to embed.

## What it actually does
Engineering repository for the Loom language: a compiler (C++ subset or Loom IR) emitting ELF, HSACO, SPIR-V and WebAssembly. A shared runtime (CPU, Vulkan, AMD GPU and NPU natively via `libamdf`) runs without ROCm. `loom-serve` hosts several models over HTTP. `libhrx` offers a C API with a HIP compatibility layer.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["Programme C++ ou Loom IR"] --> B["Compilateur Loom"]
  B --> C["Runtime partagé HAL"]
  C --> D["libamdf GPU et NPU AMD"]
  C --> E["Vulkan ou CPU"]
  B --> F["loom-serve"]
```

## Trying it
No documented command: the README points to the build guide (Bazel, CMake) and to loom-dev.

## Cost and gotchas
Free. AMD hardware for the native targets. "Tech preview": shifting interfaces, uneven target coverage. The project says it was built with the help of agents.

## What it is not
Not an official ROCm component. It is not the entry point for running a model: see loom-dev.

## Alternatives
No alternative named; the shared runtime comes from IREE.

## For you
Keep an eye on it: an interesting lead for AMD inference without ROCm, but in preview and centered on AMD hardware.
