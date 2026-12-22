# mercedes-benz/ardep

> Zephyr hardware and software platform for prototyping automotive devices with CAN and LIN.

## The problem
Prototyping an automotive ECU means assembling transceivers, diagnostics and firmware updates.

## What it actually does
Development board with CAN, LIN and a built-in debugger, plus a power shield (6 outputs, 48 V, 3 A).
Zephyr framework with UDS diagnostics (ISO 14229) and firmware update over UDS.
Examples and scripts provided.

## How it is wired
```mermaid
flowchart TD
  HW["hardware/mainboard"] --> BRD["boards/mercedes"]
  BRD --> DRV["drivers/can lin"]
  DRV --> LIB["lib/uds et can_router"]
  MOD["modules/iso14229"] --> LIB
  LIB --> SMP["samples"]
  FL["firmware_loader/src"] --> LIB
```

## Trying it
No command in the README: follow the "Getting Started Guide".

## Cost and gotchas
The hardware has to be bought or manufactured; the Crowd Supply campaign by Frickly Systems was announced as upcoming. You need to know Zephyr.

## What it is not
It is not a platform certified for series production: it is a prototyping tool.

## Alternatives
No alternative named in the README.

## For you
Ignore: automotive embedded, out of scope unless your data comes from a CAN bus.
