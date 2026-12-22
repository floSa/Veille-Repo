# shadps4-emu/shadPS4

> PlayStation 4 **emulator** in C++ for Windows, Linux and macOS, still young.

## The problem
PS4 games only run on the console.
Running them on PC requires reimplementing the system libraries and graphics rendering.

## What it actually does
The repository contains the emulator core, without a graphical interface: that is in QtLauncher.
It loads a game, emulates the PS4 libraries, recompiles shaders and renders via Vulkan.
Keyboard, mouse and controller input is supported, with per-game settings.
Some firmware modules must be extracted from your own console.

## How it is wired
```mermaid
flowchart TD
  L["Loader"] --> M["Memory Management"]
  C["CPU Emulation"] --> M
  C --> B["Library Implementation"]
  C --> V["Video Core"]
  V --> S["Shader Recompiler"]
  S --> R["Vulkan Renderer"]
  I["Input Handling"] --> C
```

## Trying it
```bash
shadPS4 CUSA00001
shadPS4 --fullscreen true --config-clean CUSA00001
shadPS4 /path/to/game.elf
```

## Cost and gotchas
Firmware modules and games to be extracted from a console you own. Plan for a Vulkan-compatible GPU.
On macOS, version 26.0 minimum; Intel Macs are not supported.

## What it is not
Not a flawless experience: the project says it is at an early stage.
Not an application with an interface: you need QtLauncher for everyday use.

## Alternatives
- QtLauncher (companion project): the recommended route for end users.

## For you
Unrelated to data or MLOps; interesting only if you want to study a shader recompiler in C++.
