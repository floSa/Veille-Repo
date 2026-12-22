# iDroid-Project/openiBoot

> **Free bootloader to run Linux or Android on old Apple devices.**

## The problem
Apple's original bootloader only boots iOS.

## What it actually does
Initializes the hardware according to the platform, displays a boot menu configurable through `menu.lst`.
Reads kernels from the NAND through FTL and HFS layers.
Covers the iPhone 2G to 4, the iPad 1G and the Apple TV 2G.

## How it is wired
```mermaid
flowchart TD
  INIT["openiboot.c"] --> CMD["commands.c"]
  INIT --> MENU["menu/menu.c"]
  INIT --> PLAT["plat-a4/"]
  PLAT --> NAND["nand.c et ftl.c"]
  MENU --> HFS["hfs/"]
  CMD --> USB["usb.c"]
```

## Trying it
```bash
scons iPhone3GS
scons iPhone4
```

## Cost and gotchas
Writing to NAND on an A4 chip can permanently damage the device, according to the README.
Project stopped since 2022, very old hardware.

## What it is not
Not usable on a recent iPhone.
Not a ready-to-use Android system.

## Alternatives
None named in the README.

## For you
Skip: risky hardware archaeology, unrelated to data.
