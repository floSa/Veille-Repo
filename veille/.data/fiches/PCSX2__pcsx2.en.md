# PCSX2/pcsx2

> Open source **PlayStation 2 emulator** for Windows, Linux and Mac.

## The problem
PS2 games do not run on a PC without emulating its hardware.

## What it actually does
It combines MIPS interpreters and recompilers with a virtual machine managing memory.
Subsystems emulate graphics, sound, disc and peripherals.
A Qt interface includes settings and a debugger.

## How it is wired
```mermaid
flowchart TD
  UI["pcsx2-qt"] --> CORE["Emulation Core"]
  CORE --> GS["pcsx2/GS"]
  CORE --> SPU["SPU2"]
  CORE --> CD["CDVD"]
  CORE --> DEV["DEV9"]
  CORE --> DBG["DebugTools"]
```

## Trying it
No documented command: download the installers from the project website.

## Cost and gotchas
Free, but you need a BIOS dumped from a legitimately owned PS2 console.
The hardware configuration is described in the external documentation.

## What it is not
It provides neither games nor BIOS.
Compatibility with the whole game library is not guaranteed.

## Alternatives
No alternative named in the README.

## For you
Skip: a console emulator, with no application to data, AI or MLOps.
