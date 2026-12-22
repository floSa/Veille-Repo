# ophub/amlogic-s9xxx-armbian

> **Armbian images for Amlogic, Rockchip and Allwinner TV boxes**, to turn them into small servers.

## The problem
Unused Android TV boxes are not officially supported by Armbian.

## What it actually does
Rebuilds images per board, locally with `rebuild` or through GitHub Actions.
Commands to install to eMMC, update the kernel, back up the original system and install software.

## How it is wired
```mermaid
flowchart TD
  COM["common-files"] --> ARM["Systeme Armbian"]
  AML["platform-files/amlogic"] --> ARM
  RK["platform-files/rockchip"] --> ARM
  AW["platform-files/allwinner"] --> ARM
  DIFF["different-files"] --> ARM
  ARM --> DEV["Appareil ARM"]
```

## Trying it
```bash
git clone --depth 1 https://github.com/ophub/amlogic-s9xxx-armbian.git
sudo ./rebuild -b s905x3 -k 6.6.12
armbian-install
```

## Cost and gotchas
Default password root / 1234 over SSH: change it right away.
Flashing the eMMC can brick the device; back up with `armbian-ddbr` first.

## What it is not
It is not the official Armbian project.
Support depends on the exact board model.

## Alternatives
- ophub/amlogic-s9xxx-openwrt (named as amlogic-s9xxx-openwrt): for a router rather than a server.
- ophub/fnnas: for NAS use.

## For you
Skip for work: homelab tinkering, no GPU and no power for AI workloads.
