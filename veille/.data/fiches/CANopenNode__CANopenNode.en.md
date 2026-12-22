# CANopenNode/CANopenNode

> CANopen protocol **stack** in C for microcontrollers and embedded systems.

## The problem
Implementing CANopen (CiA 301) on a CAN bus by hand is long and prone to non-conformities.

## What it actually does
Provides an object dictionary, NMT, heartbeat, PDO, SDO, SYNC, LSS, gateway and CiA 304 safety.
Non-blocking code, usable with or without an operating system.
The target-specific CAN driver has to be written or taken from an associated project.

## How it is wired
```mermaid
flowchart TD
  MAIN["example/main_blank.c"] --> CO["CANopen.c"]
  CO --> OD["CO_ODinterface.c"]
  CO --> PDO["CO_PDO.c"]
  CO --> SDO["CO_SDOserver.c"]
  CO --> NMT["CO_NMT_Heartbeat.c"]
  CO --> DRV["CO_driver_blank.c"]
```

## Trying it
```bash
git checkout v2.0-master
sudo apt install doxygen graphviz pdf2svg; doxygen > /dev/null
```

## Cost and gotchas
Free. The example compiles anywhere but talks to no CAN hardware.
The object dictionary editor is an external tool.

## What it is not
Not ready-to-flash firmware.
The first command above only serves to go back to an older version.

## Alternatives
- CANopenLinux: the same stack integrated with Linux.
- CANopenSTM32: integration for STM32.

## For you
Skip it unless you have an industrial or robotics project on a CAN bus: it is embedded C.
