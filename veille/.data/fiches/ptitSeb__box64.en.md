# ptitSeb/box64

> **x86_64 user-space emulator** to run Linux programs on Arm, RISC-V or LoongArch.

## The problem
Many programs and games exist only for x86_64 and do not run on an Arm or RISC-V machine.

## What it actually does
Interprets x86_64 code and recompiles it on the fly (DynaRec), announced 5 to 10 times faster than the interpreter alone. Redirects system calls to native libraries. Caches the generated code (up to 2 GB) and handles Wine and Proton.

## How it is wired
```mermaid
flowchart TD
  conf["system/box64.box64rc"] --> ctx["src/box64context.c"]
  ctx --> emu["src/emu"]
  emu --> dyn["src/dynarec"]
  emu --> wrap["src/wrapped"]
  emu --> wrap32["src/wrapped32"]
  gen["wrapperhelper"] --> wrap
```

## Trying it
```bash
box64 ./program [args]
box64-bash
box64 -k
```

## Cost and gotchas
Free. 64-bit little-endian host with 64-bit libraries; Box86 or Box32 (still experimental) for 32-bit.

## What it is not
Not a virtual machine: Linux only, in user space. Compatibility varies with the games and the available OpenGL.

## Alternatives
- Box86: for 32-bit binaries.

## For you
Watch it if you deploy on ARM (edge, Raspberry Pi) and a dependency only exists for x86_64; otherwise useless.
