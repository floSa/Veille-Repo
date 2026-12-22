# raspberrypi/pico-examples

> Official collection of C examples for Raspberry Pi Pico boards and their SDK.

## The problem
Programming a microcontroller from the documentation alone takes a long time. A compiling starting point for each peripheral is missing.

## What it actually does
Each folder illustrates a feature: GPIO, I2C, SPI, DMA, PIO, dual core, Wi-Fi, Bluetooth. A root CMake includes all subfolders and produces one UF2 binary per example. Most target RP2040 and RP2350, some only one of them. Precompiled UF2 files exist for first trials.

## How it is wired
```mermaid
flowchart TD
  SDK["pico_sdk_import.cmake"] --> CM["CMakeLists.txt"]
  CM --> I2C["i2c"]
  CM --> PIO["pio"]
  CM --> MC["multicore"]
  CM --> WF["pico_w/wifi"]
  CM --> BT["bluetooth/btstack_examples"]
```

## Trying it
No complete command in the README, which points to the getting started guide and to the pico-sdk README. It cites the CMake options `-DPICO_PLATFORM=rp2350` and `-DPICO_BOARD=pico2`.

## Cost and gotchas
You need the SDK, a C toolchain and a board. Wi-Fi, Bluetooth and FreeRTOS require the right board or additional paths.

## What it is not
These are not finished applications or MicroPython. Some examples access the hardware in discouraged ways, for teaching purposes.

## Alternatives
None named in the README.

## For you
Skip unless you have an embedded project with a Pico: it is a hardware reference, not a data or MLOps tool.
