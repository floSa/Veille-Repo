# FEX-Emu/FEX

> **Emulator that runs 32- and 64-bit x86 Linux programs on ARM64 machines.**

## The problem
x86 binaries do not run on ARM64. Recompiling is impossible when the source code is not available.

## What it actually does
Translates x86 code into an intermediate representation and then into ARM64 code on the fly. It can forward OpenGL or Vulkan calls to the host libraries, works with Wine or Proton for Windows games, and offers an experimental code cache and per-application settings through FEXConfig.

## How it is wired
```mermaid
flowchart TD
  fi["FEXInterpreter"] --> loader["Chargeur ELF"]
  loader --> ir["IREmitter et PassManager"]
  ir --> jit["JIT"]
  jit --> emit["CodeEmitter"]
  emit --> cache["CodeCache"]
  cache --> linux["LinuxEmulation"]
  cache --> thunks["ThunkLibs"]
```

## Trying it
```bash
curl --silent https://raw.githubusercontent.com/FEX-Emu/FEX/main/Scripts/InstallFEX.py | python3
```

## Cost and gotchas
ARMv8.0-a hardware minimum with FEAT_FP and FEAT_CRC32, plus an x86-64 RootFS to download. The install script targets Ubuntu and runs straight from the network: read it first.

## What it is not
Not a full virtual machine, and not native performance: emulation has a cost, especially around the memory model.

## Alternatives
- qemu-user: comparable solution cited by the README.
- box64: another x86-on-ARM64 emulator cited.

## For you
Worth watching if you deploy on ARM servers or boards and a dependency only exists for x86; otherwise irrelevant.
