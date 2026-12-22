# raspberrypi/pico-sdk

> **Official C and C++ kit** for programming the Raspberry Pi RP2040 and RP2350 microcontrollers.

## The problem
Programming a microcontroller from registers and the datasheet is slow.

## What it actually does
Provides headers, libraries and a CMake or Bazel build system.
Covers PIO, timers, USB, multicore, Wi-Fi and Bluetooth.
A single program runs, with a classic `main()`.
Also compiles to RISC-V for the RP2350.

## How it is wired
```mermaid
flowchart TD
  EXT["pico_sdk_import.cmake"] --> CM["pico_sdk_init.cmake"]
  CM --> TC["cmake/"]
  TC --> RP["src/rp2_common"]
  RP --> COM["src/common"]
  BRD["src/boards"] --> RP
  PIO["tools/pioasm"] --> RP
```

## Trying it
```bash
sudo apt install cmake python3 build-essential gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib
cmake -S . -B build
cmake --build build --target hello_world
```

## Cost and gotchas
You need a Pico board, CMake 3.13 or later and a cross compiler. Specify `PICO_BOARD` for other boards.

## What it is not
It is not an operating system. It is not MicroPython, which is built on top of it.

## Alternatives
- raspberrypi/pico-extras: libraries not yet integrated into the kit.

## For you
Skip unless you have an embedded project with sensors: the work is done in C, far from the usual data tools.
