# armbian/build

> **Framework for building** Debian or Ubuntu images for single-board computers and embedded systems.

## The problem
Producing a Linux image tailored to a specific board means assembling kernel, bootloader and system by hand.

## What it actually does
Builds kernel, bootloader and filesystem into an image, natively, cross-compiled or in a container, for x86_64, aarch64, armhf and riscv64. Applies per-board patches and generates CI matrices.

## How it is wired
Simplified diagram based on the chart.
```mermaid
flowchart TD
  op["Opérateur"] --> fw["compile.sh"]
  fw --> kern["Noyau"]
  fw --> boot["Bootloader"]
  fw --> root["Système de fichiers"]
  fw --> img["Image OS"]
  patch["patching.py"] --> conf["patching_config.py"]
```

## Trying it
```bash
git clone https://github.com/armbian/build
cd build
./compile.sh
```

## Cost and gotchas
8 GB of RAM, about 50 GB of disk and root rights. Native Debian 13 or Armbian host, otherwise Docker.

## What it is not
Not the way to simply flash a board: Armbian Imager provides ready-made images.

## Alternatives
None named as a substitute in the README.

## For you
Worth watching if you do edge inference on ARM boards and need to control the image.
