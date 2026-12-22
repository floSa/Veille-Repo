# sp00nznet/xboxrecomp

> **Toolkit that statically recompiles Xbox games into native C code, for porters.**

## The problem
Running an Xbox game off the console usually goes through an emulator, which is hard to modify.

## What it actually does
Python scripts read the XBE executable, disassemble it, identify the functions and translate the x86 into C. The generated code links against replacement libraries: kernel, D3D8, sound, GPU, controllers. The first run crashes: tuning is iterative.

## How it is wired
```mermaid
flowchart TD
  DIS["tools/disasm"] --> FID["tools/func_id"]
  FID --> REC["tools/recomp"]
  REC --> TPL["templates/new-game"]
  TPL --> KER["src/kernel"]
  KER --> NV["src/nv2a"]
  D3D["src/d3d"] --> NV
```

## Trying it
```bash
git clone https://github.com/sp00nznet/xboxrecomp.git
cd xboxrecomp
cmake -S . -B build
cmake --build build --config Release
```

## Cost and gotchas
Python 3.10+ with capstone, CMake, MSVC, Clang or GCC. You must own the game disc. Parts derived from xemu are under LGPL.

## What it is not
It is neither an emulator nor an automatic port: the repository only produces libraries, and each game requires manual debugging.

## Alternatives
None retained: the README cites emulators without naming them as repositories.

## For you
Skip, since this is game reverse engineering, instructive but outside the data, AI and MLOps field.
