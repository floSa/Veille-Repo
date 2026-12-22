# OpenStickCommunity/GP2040-CE

> **Gamepad firmware** for RP2040 boards, aimed at makers of game controllers.

## The problem
Building a multi-platform arcade stick requires low-latency, configurable firmware.

## What it actually does
14 input modes (PC, consoles, Steam Deck), SOCD modes, LEDs and OLED screen.
Configuration through an embedded web interface, stored according to `config.proto` via nanopb.
Average latency measured at 0.76 ms in XInput according to the README.

## How it is wired
```mermaid
flowchart TD
  C["CMakeLists.txt"] --> S["src"]
  S --> D["src/drivers"]
  S --> A["src/addons"]
  P["proto/config.proto"] --> N["lib/nanopb"]
  N --> S
  W["www/src"] --> S
```

## Trying it
No command documented in the README: see the installation and wiring pages.

## Cost and gotchas
Hardware to buy: RP2040 board, buttons and wiring.
Compatibility with some consoles is to be checked in the documentation.

## What it is not
It is not PC software: it is flashed onto the board.

## Alternatives
None named in the README.

## For you
Skip for work: a gaming hardware project, outside the data field.
