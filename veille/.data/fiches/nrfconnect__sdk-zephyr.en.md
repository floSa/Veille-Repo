# nrfconnect/sdk-zephyr

> **Nordic's version** of the Zephyr real-time operating system, for developers of constrained embedded devices.

## The problem
Programming varied microcontrollers requires common drivers, network stacks and hardware layer. Rewriting them per chip is untenable.

## What it actually does
It provides a small-footprint kernel for ARM, x86, RISC-V and other architectures. The chosen board determines the chip and the hardware description. Applications use drivers and subsystems, including Bluetooth, networking and USB, through a common API.

## How it is wired
```mermaid
flowchart TD
  west["west.yml"] --> cmake["CMakeLists.txt et Kconfig"]
  cmake --> boards["boards/"]
  boards --> soc["soc/"]
  soc --> arch["arch/"]
  drivers["drivers/"] --> api["include/zephyr"]
  subsys["subsys/"] --> api
  samples["samples/"] --> api
```

## Trying it
No command documented in the README, which points to the online getting-started guide.

## Cost and gotchas
You need a cross-compilation toolchain and target hardware. Apache-2.0 licence.

## What it is not
It is not the original Zephyr, maintained at `zephyrproject-rtos/zephyr`, and it is not a system for an ordinary computer.

## Alternatives
zephyrproject-rtos/zephyr: the upstream project, preferable without Nordic hardware.

## For you
Skip unless you have an embedded project on a Nordic chip: embedded AI is not covered in the README.
