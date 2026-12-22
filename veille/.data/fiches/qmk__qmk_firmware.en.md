# qmk/qmk_firmware

> **Keyboard firmware** for customizable keyboards on AVR and ARM microcontrollers, aimed at hobbyists.

## The problem
A factory keyboard imposes its layout and functions. Rewriting them means dealing with the USB protocol and the hardware of each board.

## What it actually does
Provides the keyboard logic in `quantum/`, the USB protocol in `tmk_core`, drivers and `platforms/` layers. Thousands of boards are described in `keyboards/`. The Makefile or the Python CLI picks a board and produces the binary.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile et builddefs/"] --> KB["keyboards/"]
  PY["lib/python CLI qmk"] --> DA["data/"]
  DA --> KB
  KB --> QT["quantum/"]
  QT --> TMK["tmk_core/protocol"]
  QT --> DR["drivers/"]
  TMK --> PF["platforms/"]
```

## Trying it
No command documented in the README, which points to docs.qmk.fm.

## Cost and gotchas
Free. You need a compatible keyboard and an AVR or ARM toolchain; the steps are in the external documentation.

## What it is not
It is not OS-side remapping software: you reprogram the keyboard itself. GPL-2.0 applies to distributed derivatives.

## Alternatives
- tmk_keyboard: the firmware QMK comes from.

## For you
Skip for work, since this is embedded firmware for keyboards, useful only out of personal taste.
