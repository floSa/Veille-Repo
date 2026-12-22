# par274/sharpemu

> **Experimental PlayStation 5 emulator** for Windows and Linux, written in C#.

## The problem
Studying the console's architecture without dedicated hardware is impossible.

## What it actually does
Loads the `eboot.bin` of real games and executes their native CPU instructions.
Partially handles the GPU, with Vulkan output.
Experimental PS4 backward compatibility mode.
Graphical interface and command line.

## How it is wired
```mermaid
flowchart TD
  GUI["SharpEmu.GUI"] --> CORE["SharpEmu.Core"]
  CORE --> HLE["SharpEmu.HLE"]
  HLE --> LIBS["SharpEmu.Libs"]
  LIBS --> SH["ShaderCompiler"]
  TST["tests"] --> LIBS
```

## Trying it
```bash
git clone https://github.com/sharpemu/sharpemu.git
dotnet build
./SharpEmu "/path/to/game/eboot.bin" --log-to-file
```

## Cost and gotchas
Free (GPL-2.0). Vulkan GPU and recent drivers required; games obtained legally from your console. Only sharpemu.app is official.

## What it is not
It is not a way to play comfortably: variable compatibility and performance.
No firmware or game supplied.

## Alternatives
- sharpemu/sharpemu-mac: macOS version maintained separately.

## For you
Skip: console emulation, outside the data and AI field.
