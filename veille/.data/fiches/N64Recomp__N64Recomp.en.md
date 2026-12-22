# N64Recomp/N64Recomp

> **Static recompiler that turns Nintendo 64 binaries into portable C code.**

## The problem
Porting an N64 game usually goes through an emulator or a full decompilation, slow and laborious.

## What it actually does
From a toml file and an elf, splits the binary into functions and translates each MIPS instruction literally into C. Handles relocatable overlays, a single-file mode for patches, and side tools for RSP microcode and mods.

## How it is wired
```mermaid
flowchart TD
  toml["src/config.cpp"] --> main["src/main.cpp"]
  elf["src/elf.cpp"] --> main
  main --> ana["src/analysis.cpp"]
  ana --> rec["src/recompilation.cpp"]
  rec --> ops["src/operations.cpp"]
  ops --> cgen["src/cgenerator.cpp"]
  rsp["rsp_recomp.cpp"] --> cgen
```

## Trying it
```bash
git clone --recurse-submodules
git submodule update --init --recursive
cmake --build .
```
The clone command is quoted without a URL in the README.

## Cost and gotchas
CMake 3.20 and a C++20 compiler. You need an elf with symbols, hence prior disassembly work, and a runtime such as N64ModernRuntime to run the output.

## What it is not
Neither an emulator nor a ready-to-play port. The options are not documented and some modern gcc optimizations can trip it up.

## Alternatives
- jamulator: static recompilation for NES binaries, mentioned.

## For you
Skip it: a fine compilation technique, but of no use for data or MLOps.
