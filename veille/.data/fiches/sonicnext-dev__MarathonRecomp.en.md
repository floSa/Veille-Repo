# sonicnext-dev/MarathonRecomp

> Unofficial PC **port** of Sonic the Hedgehog (2006) for Xbox 360 by static recompilation.

## The problem
The game only exists on old consoles and does not run natively on PC.

## What it actually does
Converts PowerPC code and shaders to C++ and HLSL with XenonRecomp and XenosRecomp.
Runs on Windows, Linux and macOS, with optional fixes.
The game files are supplied by the user.

## How it is wired
```mermaid
flowchart TD
  CFG["config/"] --> LIB["MarathonRecompLib/"]
  LIB --> APP["app.cpp"]
  APP --> GPU["gpu/"]
  APP --> HID["hid/"]
  APP --> PAT["patches/"]
  APP --> OS["os/"]
```

## Trying it
No command to install: download the release and run the executable (`--install` reruns the installer).

## Cost and gotchas
You need a legal Xbox 360 copy and know how to extract it; Direct3D 12, Vulkan 1.2 or Metal 3 GPU, 8 GB of memory.

## What it is not
No game file is included.
The PS3 version cannot be used.

## Alternatives
Not documented (Zelda 64: Recompiled is cited as an example of the same technique for another game).

## For you
Skip: of gaming and reverse-engineering interest, with no use in data or AI.
