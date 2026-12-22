# Vita3K/Vita3K

> Experimental **PlayStation Vita emulator** for Windows, Linux, macOS and Android.

## The problem
Vita games and homebrews are tied to a discontinued console.
This emulator runs them on other machines.

## What it actually does
Emulates the processor, GPU (OpenGL or Vulkan), audio, kernel and system modules.
Runs most homebrews and commercial games, according to the README.
Graphical interface and module generation tools.

## How it is wired
```mermaid
flowchart TD
  CORE["Emulator Core"] --> CPU["CPU Emulation"]
  CPU --> MEM["Memory Management"]
  CORE --> R["Renderer"]
  CORE --> K["Kernel & System Modules"]
  CORE --> IO["I/O and Filesystem"]
  CORE --> GUI["User Interface"]
```

## Trying it
No command documented: download a build; building is described in building.md.

## Cost and gotchas
Free, GPL-2.0. Requires up-to-date graphics drivers and, on Windows, the Visual C++ redistributable.
You need your own game dumps.

## What it is not
An early-stage project: crashes, glitches and poor performance are to be expected.
No affiliation with Sony.

## Alternatives
not documented in the README.

## For you
Skip: console emulation, unrelated to data or AI.
