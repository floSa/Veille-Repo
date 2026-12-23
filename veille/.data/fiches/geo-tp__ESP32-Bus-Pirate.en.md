# geo-tp/ESP32-Bus-Pirate

> **ESP32 firmware** for bus and protocol analysis, in the style of the Bus Pirate.

## The problem
Testing a sensor or a memory otherwise requires a setup and a program specific to each protocol.
Dedicated tools pile up on the bench.

## What it actually does
A command typed in a shell (serial or web) goes through a controller, then through a service interface that calls a driver from lib/.
Covers I2C, SPI, UART, 1-Wire, CAN, JTAG, infrared and several radios.
The tests replace the services with fakes, without hardware.
Python scripts through the serial port.

## How it is wired
```mermaid
flowchart TD
  M["src/main.cpp"] --> SH["src/Shells"]
  SH --> CT["src/Controllers"]
  CT --> IF["src/Interfaces"]
  IF --> SV["src/Services"]
  SV --> RF["lib/RF24"]
  SV --> PN["lib/PN532"]
  T["test"] --> CT
  W["webui/index.h"] --> SH
```

## Trying it
```bash
mode
help
scan
sniff
```
Commands to type in the firmware terminal, after installation with the Web Flasher.

## Cost and gotchas
Free apart from the ESP32 board; 3.3 V or 5 V only.
The offensive radio and network functions (deauthentication, replay) require authorization and compliance with regulations.

## What it is not
Not the original Bus Pirate hardware, nor an oscilloscope.
The README is identical to that of geo-tp/ESP32-Bit-Pirate: do not count the two as distinct projects.

## Alternatives
No third-party repository named in the README.

## For you
Skip for a data or MLOps profile: an electronics topic, and an apparent duplicate of the previous repository.
