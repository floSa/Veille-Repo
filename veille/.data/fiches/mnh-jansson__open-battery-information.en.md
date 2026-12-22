# mnh-jansson/open-battery-information

> **Arduino firmware** reading the state of battery management circuits, for repair.

## The problem
Batteries are thrown away because their BMS stays locked after a temporary fault.

## What it actually does
An Arduino Uno or ESP32-C3 queries the battery over a modified OneWire bus and sends model, voltages, temperatures and cycles to a web interface through a serial port.

## How it is wired
```mermaid
flowchart TD
  P["platformio.ini"] --> M["src/main.cpp"]
  M --> O["OneWire2.cpp"]
  O --> B["batterie avec BMS"]
  M --> W["interface web Web Serial"]
  V["get_version.py"] --> P
```

## Trying it
No documented command: flash from Chrome or Edge, or with PlatformIO in VS Code.

## Cost and gotchas
A board to buy and wiring to do. Handling a faulty battery carries a real risk.

## What it is not
Does not guarantee repair. The Python desktop application is abandoned and the web interface is no longer in this repository.

## Alternatives
not documented

## For you
Watch only if you repair hardware: otherwise nothing to reuse in data.
