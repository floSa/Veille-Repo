# analogdevicesinc/linux

> **Linux kernel branch** with Analog Devices drivers for AMD/Xilinx FPGAs and Raspberry Pi.

## The problem
ADI components on these boards need suitable drivers and configuration.
The README gives no further detail.

## What it actually does
It is a kernel tree where ADI options select the drivers (sensors, converters, video, audio).
The device tree describes the target platform.
Documentation is on an external site.

## How it is wired
```mermaid
flowchart TD
  K["Kconfig.adi"] --> M["Makefile"]
  M --> A["arch/arm et arm64"]
  D["include/dt-bindings"] --> A
  A --> C["kernel/"]
  C --> I["drivers/iio"]
  C --> S["sound/soc"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Target hardware required, plus kernel compilation skills.
The license needs checking.

## What it is not
It is not a ready-to-install distribution.
It is not the mainline kernel.

## Alternatives
No alternative named in the README.

## For you
Skip: only useful with ADI hardware, outside data or AI work.
