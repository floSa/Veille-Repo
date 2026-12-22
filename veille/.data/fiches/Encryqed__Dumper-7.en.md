# Encryqed/Dumper-7

> C++ SDK generator for Unreal Engine 4 and 5 games, intended for modders.

## The problem
A compiled game does not expose its internal structures.
Reconstructing them by hand takes a long time.

## What it actually does
A DLL built in x64-Release, injected into the game, reads the engine structures and writes an SDK (by default under C:\Dumper-7).
Undetected offsets are overridden in Generator.cpp.
A Dumper-7.ini file sets the delay, the trigger key and the output folder.

## How it is wired
```mermaid
flowchart TD
  SLN["Dumper-7.sln"] --> ST["Settings"]
  ST --> EN["Engine"]
  PL["Platform"] --> EN
  UT["Utils"] --> EN
  EN --> GN["Generator"]
  GN --> DOC["UsingTheSDK.md"]
```

## Trying it
No documented command: build in x64-Release then inject the DLL. Example configuration from the README:
```bash
# Dumper-7.ini
# [Settings]
# SleepTimeout=30
# DumpKey=0x77
```

## Cost and gotchas
Windows and Visual Studio. No licence: reuse is not authorised by default.
Injecting into a game may breach its terms of use.

## What it is not
Not a turnkey mod editor. Some games require manual adjustments, and a crash is possible.

## Alternatives
None named in the README.

## For you
Skip it: game reverse engineering, unrelated to data or MLOps, and without a licence.
