# earlephilhower/arduino-pico

> **Arduino core for all Raspberry Pi Pico RP2040 and RP2350 boards.**

## The problem
Programming a Pico with the raw SDK is harder than with Arduino.
The Arduino library ecosystem would then stay out of reach.

## What it actually does
It ports the Arduino API to ARM and RISC-V with the Pico SDK and a GCC toolchain.
WiFi, Bluetooth, Ethernet, TLS, OTA updates, LittleFS, FreeRTOS and dual core.
The PIOs generate servos, tones, I2S and software serial ports without jitter.

## How it is wired
```mermaid
flowchart TD
  bt["boards.txt"] --> co["cores/rp2040"]
  pt["platform.txt"] --> co
  bt --> va["variants/"]
  co --> li["libraries/"]
  tl["tools/libpico"] --> lb["lib/"]
  lb --> co
```

## Trying it
```bash
mkdir -p ~/Arduino/hardware/pico
git clone https://github.com/earlephilhower/arduino-pico.git ~/Arduino/hardware/pico/rp2040
cd ~/Arduino/hardware/pico/rp2040
git submodule update --init --recursive
cd tools
python3 ./get.py
```

## Cost and gotchas
You need a Pico board; the Flatpak and Windows Store versions of Arduino hamper detection.
Core under LGPL, with many components under various licenses.

## What it is not
It is not the official SDK nor the Arduino IDE.
It is not an embedded model framework.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a good base for prototyping a sensor that feeds a data pipeline, to use only if you do embedded work.
