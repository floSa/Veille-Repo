# mamedev/mame

> A **multi-machine preservation emulator**, for bringing old arcade cabinets, computers and consoles back to life.

## The problem
Old hardware is disappearing and its software with it, for lack of executable documentation on how it works.

## What it actually does
Each driver describes a system's hardware: processors, peripherals, video, audio.
The code serves as documentation, and being able to run the software validates its accuracy.
A Lua engine exposes the machine and rendering to scripts. MAME absorbed the MESS project.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> LUA["luaengine.cpp"]
  LUA --> PIPE["pipeline.cpp pilote"]
  PIPE --> CPU["CPU emules"]
  PIPE --> VID["Sortie video"]
  PIPE --> AUD["Sortie audio"]
  ATA["atastorage.cpp"] --> HD["Image disque"]
```

## Trying it
```bash
make
make SUBTARGET=tiny
```

## Cost and gotchas
Long C++ compilation for a full build; `SUBTARGET=tiny` limits the systems.
macOS requires Xcode and SDL 2.0, Windows a MinGW-w64 environment.

## What it is not
The README provides neither games nor ROMs.
It is not a performance project: accuracy comes first.
Contributions are made under BSD-3-Clause, LGPL-2.1 or GPL-2.0, to be checked before reuse.

## Alternatives
No alternative named in the README.

## For you
Skip it: a retro-emulation project, with nothing for data or AI beyond curiosity about C++ architecture.
