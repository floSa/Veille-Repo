# lcdyk0517/arkos4clone

> **ArkOS images adapted to unsupported RK3326 handheld consoles.**

## The problem
Clone consoles with an RK3326 chip do not boot properly with the original ArkOS images.

## What it actually does
Scripts combine an ArkOS or dArkOS image with modified kernels, DTBs, firmware and emulators.
`dtb_selector` then copies the device-specific configuration to the SD card.
GitHub Actions builds and publishes the images.

## How it is wired
```mermaid
flowchart TD
  CI["GitHub Actions"] --> BI["build_image.sh"]
  BI --> MA["mount_arkos.sh"]
  BI --> RF["replace_file"]
  BI --> CS["consoles - boot.ini et DTB"]
  SEL["dtb_selector.go"] --> CS
  BI --> UB["uboot"]
```

## Trying it
No documented command in the supplied README.

## Cost and gotchas
Free. A wrongly chosen DTB changes how the kernel sees the board. The repository ships binaries and firmware.

## What it is not
It is not an operating system written from scratch but a layer over ArkOS. The supplied README names little more than the contributors; the description comes from the code.

## Alternatives
No alternative named in the README.

## For you
Skip it, as it is game console tinkering with no professional use for you.
