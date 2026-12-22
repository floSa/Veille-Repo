# u-boot/u-boot

> **Boot loader** for PowerPC, ARM, MIPS and other embedded boards.

## The problem
An embedded board needs to initialise its hardware before it can start a system.

## What it actually does
Initialises and tests the hardware, loads and runs code, notably Linux with its device tree.
Network or disk boot, extensible console commands, per-board configurations in `configs/`.
A sandbox target allows compiling it under Linux.

## How it is wired
```mermaid
flowchart TD
  mon["common/main.c"] --> boot["bootm.c"]
  boot --> fdt["fdt.c"]
  mon --> net["api_net.c"]
  mon --> disk["api_storage.c"]
  mon --> usb["cmd/usb_mass_storage.c"]
  usb --> gad["f_mass_storage.c"]
```

## Trying it
```bash
cd u-boot
make TQM823L_defconfig
```

## Cost and gotchas
You need the target board and its cross-compilation toolchain. Licence not identified by GitHub: check it.

## What it is not
It is not an operating system.
A bad flash can make a board unusable, and support varies from board to board.

## Alternatives
None named in the README.

## For you
Skip unless you deploy inference on embedded hardware whose boot image you manage yourself.
