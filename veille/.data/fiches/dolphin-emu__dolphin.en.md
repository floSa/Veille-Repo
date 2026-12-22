# dolphin-emu/dolphin

> **GameCube and Wii emulator** for Windows, Linux, macOS and Android.

## The problem
Games for these consoles do not run on a PC without emulating their hardware.

## What it actually does
It runs PowerPC code through an interpreter or just-in-time compilation.
It translates graphics commands to Vulkan, OpenGL, Direct3D or Metal.
`dolphin-tool` converts, verifies and extracts disc images.

## How it is wired
```mermaid
flowchart TD
  QT["DolphinQt/Main.cpp"] --> BM["BootManager.cpp"]
  BM --> CORE["Core.cpp"]
  CORE --> SYS["System.cpp"]
  SYS --> PPC["PowerPC.cpp"]
  SYS --> FIFO["Fifo.cpp"]
  FIFO --> VK["VKMain.cpp"]
```

## Trying it
```bash
git submodule update --init --recursive
```

## Cost and gotchas
Free. You need a modern CPU and a Direct3D 11.1 or OpenGL 3.3 card. The README announces GPLv2+.

## What it is not
It provides no games.
It is not a tool outside the video game field.

## Alternatives
No alternative named in the README.

## For you
Skip it: console emulator with no data, AI or MLOps use.
