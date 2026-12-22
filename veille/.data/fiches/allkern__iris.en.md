# allkern/iris

> **PlayStation 2 emulator** for Windows, Linux and macOS, with a built-in debugger, still in development.

## The problem
Emulating the PS2, its three processors and its peripherals, remains complex, especially for studying or preserving it.

## What it actually does
Loads ISO, BIN/CUE, CHD, CSO images or ELFs, with Vulkan rendering up to 16x SSAA, a debugger and controller remapping.
Also targets the PSX DESR and PS2-based arcade machines.

## How it is wired
```mermaid
flowchart TD
  MC["main.cpp"] --> FU["frontend/ui"]
  FU --> EE["src/ee"]
  EE --> IOP["src/iop"]
  EE --> IPU["src/ipu"]
  EE --> SD["src/shared"]
  SH["shaders/"] --> FU
```

## Trying it
```bash
git clone https://github.com/allkern/iris --recursive
cd iris
cmake -S . -B build
cmake --build build -j8
```

## Cost and gotchas
Free, requires CMake and the Vulkan SDK, plus a PS2 BIOS dump. On Windows, only GCC is supported.

## What it is not
Not yet an emulator for playing comfortably: most games run at very low framerates for lack of a JIT.
No BIOS or games supplied.

## Alternatives
- None cited in the README.

## For you
Skip: interesting for someone studying emulation, nothing to reuse in data or MLOps.
