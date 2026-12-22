# ophub/fnnas

> Scripts building images of the FnNAS NAS system for Arm64 TV boxes.

## The problem
Unused Android TV boxes cannot serve as a NAS as they are.

## What it actually does
Rebuilds the official image for Amlogic, Rockchip and Allwinner chips.
Installs to eMMC, updates the kernel with a backup, and backs up the original system.
Runs locally or through GitHub Actions.

## How it is wired
```mermaid
flowchart TD
  SCR["make-fnnas"] --> PF["platform-files"]
  PF --> AM["amlogic"]
  PF --> RK["rockchip"]
  PF --> AW["allwinner"]
  RK2["rekernel"] --> SCR
  UPD["fnnas-update"] --> RK2
```

## Trying it
```bash
git clone --depth 1 https://github.com/ophub/fnnas.git
sudo ./renas -b s905x3 -k 6.18.18
fnnas-install
```

## Cost and gotchas
Compatible hardware required; back up the eMMC before writing, or you may lose the box.
The FnNAS base image is a third-party product separate from the scripts.

## What it is not
Not the source code of the FnNAS system.
Compatibility depends on the precise board model.

## Alternatives
amlogic-s9xxx-armbian or amlogic-s9xxx-openwrt to install Armbian or OpenWrt on the same boxes.

## For you
Skip: home NAS tinkering, of no interest for an MLOps platform.
