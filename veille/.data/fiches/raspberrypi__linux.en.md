# raspberrypi/linux

> **Linux kernel maintained for Raspberry Pi boards, aimed at system developers.**

## The problem
Raspberry Pi hardware requires drivers and configurations that must be followed across kernel versions.

## What it actually does
Provides the kernel tree with `rpi-*` branches, drivers and ARM architecture. Kconfig drives the build.

## How it is wired
```mermaid
flowchart TD
  CFG["Makefile et Kconfig"] --> K["kernel/"]
  ARM["arch/arm64/"] --> K
  DRV["drivers/"] --> K
  K --> FS["fs/"]
  K --> NET["net/"]
  INC["include/"] --> DRV
```

## Trying it
```bash
make htmldocs
```

## Cost and gotchas
Free. Building a kernel takes time and a badly configured kernel can prevent booting.

## What it is not
Not a complete operating system nor the upstream kernel. The README is that of the generic kernel, with no Raspberry Pi guide.

## Alternatives
None named in the README.

## For you
Useless unless you need a driver or kernel tuning on a Pi: the supplied system is enough for embedded inference.
