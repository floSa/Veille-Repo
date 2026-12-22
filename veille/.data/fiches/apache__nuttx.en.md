# apache/nuttx

> Small-footprint real-time system, POSIX compliant, for 8 to 64-bit microcontrollers.

## The problem
Programming a microcontroller with portable interfaces rather than a chip-specific SDK.

## What it actually does
An RTOS following the POSIX and ANSI standards, with APIs from other systems for the rest.
Drivers for many ARM families, USB, audio, networking.
A simulator lets you try it without a board.

## How it is wired
```mermaid
flowchart TD
  app(("Application")) --> aie["ai_engine.h"]
  aie --> drv["ai_engine.c"]
  app --> xapi["xbox-controller.h"]
  xbox["usbhost_xboxcontroller.c"] --> xapi
  app --> audio["audio.c"]
  am["AM335x drivers"] --> core["ARM core support"]
```

## Trying it
No command documented in the README, which points to the getting-started guide.

## Cost and gotchas
Free, Apache-2.0. A cross toolchain and a board are needed, apart from the simulator.

## What it is not
Not an embedded Linux.
The README details neither the supported boards nor the setup.

## Alternatives
VxWorks is cited as a source of APIs, without a repository.

## For you
Skip: low-level embedded, far from MLOps unless you have an edge project on a microcontroller.
