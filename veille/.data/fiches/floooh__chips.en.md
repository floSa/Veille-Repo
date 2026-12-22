# floooh/chips

> **8-bit chip emulators** as dependency-free C headers, for developers.

## The problem
Faithfully emulating an 8-bit machine requires modelling each chip and its wiring.

## What it actually does
Each chip receives and returns a pin mask on every cycle.
Complete machines wire these chips together; UI panels are used for debugging.

## How it is wired
```mermaid
flowchart TD
  G["codegen/z80_gen.py"] --> Z["chips/z80.h"]
  Z --> ZX["systems/zx.h"]
  M["chips/m6502.h"] --> C64["systems/c64.h"]
  C64 --> UI["ui/ui_c64.h"]
  UI --> DBG["ui/ui_dbg.h"]
```

## Trying it
No command documented; examples and tests are in the floooh/chips-test repository.

## Cost and gotchas
C99 compiler needed. Address decoding often takes shortcuts.

## What it is not
It is not a ready-to-run emulator.
The accuracy is not an electrical simulation.

## Alternatives
None cited in the README.

## For you
Ignore it for work, since retro emulation has no data use, even if the code is instructive.
