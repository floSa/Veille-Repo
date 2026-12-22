# themactep/thingino-firmware

> Free firmware for IP cameras with Ingenic SoCs, built with Buildroot.

## The problem
Original firmwares are closed and often depend on the manufacturer.

## What it actually does
Builds an image per camera from the configurations, kernel and packages.
Ships a web interface and streamer (prudynt or raptor).
Stable branch and experimental master branch.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> CAM["configs/cameras"]
  CAM --> SOC["soc/ingenic"]
  MK --> PKG["package/"]
  PKG --> WEB["thingino-webui"]
  SOC --> KER["kernels/ingenic.mk"]
  KER --> BRD["board/"]
  OVL["overlay/"] --> BRD
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/themactep/thingino-firmware
cd thingino-firmware
./build-container.sh
```

## Cost and gotchas
Compatible camera; Podman or Docker for the containerized build. The master branch can brick the camera: UART access recommended.
Back up the original firmware before flashing.

## What it is not
Not a universal firmware: reserved for supported SoCs.

## Alternatives
None named in the README.

## For you
Worth watching: interesting for a local camera feeding a vision project, without the manufacturer's cloud.
