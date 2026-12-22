# siderolabs/sbc-raspberrypi

> **Talos Linux overlay** for building Raspberry Pi and RevolutionPi images.

## The problem
Talos needs board-specific artifacts to boot on Raspberry Pi.

## What it actually does
Assembles device tree, U-Boot and firmware per profile (Pi before the 5, Pi 5, RevolutionPi).
A Go installer writes `config.txt`, which can be replaced or extended through options.

## How it is wired
```mermaid
flowchart TD
  M["Makefile et Pkgfile"] --> P["profiles/rpi_5"]
  P --> I["installers/rpi_5/src/main.go"]
  I --> C["config.txt"]
  P --> U["artifacts/u-boot"]
  P --> F["raspberrypi-firmware"]
```

## Trying it
No command in the README: it points to Image Factory and imager. Options:
```bash
configTxt
configTxtAppend
```

## Cost and gotchas
A compatible board is required.
`configTxt` replaces the whole file: prefer `configTxtAppend` to add something.

## What it is not
Neither Talos nor, by itself, a ready-to-flash image.

## Alternatives
Not documented.

## For you
Watch it if you are building a Pi Kubernetes cluster for edge MLOps; otherwise not relevant.
