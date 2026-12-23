# HighCodeh/TentacleOS

> **Beta firmware** for the High Boy board (ESP32-P4 and ESP32-C5), with a Linux simulator.

## The problem
Developing the interface of an embedded device means flashing the board at every attempt.
The High Boy also needs a structured firmware to serve as a base for derived projects.

## What it actually does
Organizes the firmware into components: drivers, services, core and applications.
Provides a native simulator that runs the LVGL interface, storage on the host and a simulated SPI bridge.
Produces screenshots without a display, usable in continuous integration.
Tests the screens and the simulated contracts with GoogleTest.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["main/main.c"] --> B["Applications"]
  B --> C["Core"]
  C --> D["Services"]
  D --> E["Drivers"]
  F["tools/hle (simulateur SDL2)"] --> B
  G["tools/hle/tests"] --> F
```

## Trying it
```bash
sudo apt install build-essential cmake git libsdl2-dev
cmake -S tools/hle -B build
cmake --build build --target hle_interactive -j
./build/hle_interactive
```

## Cost and gotchas
The simulator requires Linux, CMake 3.16, a C11/C++17 compiler, SDL2 and Internet access at the first configuration.
The High Boy board and ESP-IDF are needed for the real target.

## What it is not
It is not finished firmware: the README says it is incomplete.
The simulator covers neither Wi-Fi, nor Bluetooth, nor radio.

## Alternatives
None named in the README.

## For you
Skip: firmware tied to specific hardware, unrelated to data, AI or MLOps.
