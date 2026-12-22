# ARMmbed/mbed-os

> An **embedded system** for Cortex-M microcontrollers, for developers of connected devices.

## The problem
Writing RTOS, connectivity, storage and drivers from scratch for each board is expensive.

## What it actually does
Provides threads, event queues, drivers, network and BLE stacks, file systems, on top of a hardware layer and per-vendor ports.

## How it is wired
```mermaid
flowchart TD
  M["mbed.h"] --> R["rtos"]
  M --> D["drivers"]
  C["connectivity"] --> D
  S["storage"] --> D
  D --> H["hal"]
  H --> T["targets"]
  TO["tools"] --> T
```

## Trying it
No command documented in the README.

## Cost and gotchas
Arm has announced the end of life of Mbed. A Cortex-M board is required; in production, override the safety functions such as `mbed_die`.

## What it is not
Not a project to pick for a new product. The last push dates from 2024.

## Alternatives
No alternative named in the README.

## For you
Skip it: an end-of-life platform, not recommended even for embedded AI.
