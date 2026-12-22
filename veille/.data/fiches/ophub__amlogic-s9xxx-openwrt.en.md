# ophub/amlogic-s9xxx-openwrt

> **OpenWrt image factory** for Amlogic, Rockchip and Allwinner TV boxes turned into routers.

## The problem
Android TV boxes are not supported as-is by OpenWrt.
You have to assemble kernel, u-boot and board-specific files.

## What it actually does
The `remake` script completes a rootfs with common, per-platform and per-board files.
It produces images installable to eMMC, with kernel updates.
A GitHub action lets you build without a local machine.
Built-in commands handle swap, eMMC backup and the LED display.

## How it is wired
```mermaid
flowchart TD
  CFG["config/openwrt_main/"] --> MR["remake"]
  CF["common-files/"] --> MR
  DF["different-files/"] --> MR
  PF["platform-files/"] --> MR
  ACT["action.yml"] --> MR
  MR --> DK["config/docker/Dockerfile"]
```

## Trying it
```bash
git clone --depth 1 https://github.com/ophub/amlogic-s9xxx-openwrt.git
sudo apt-get install -y $(cat make-openwrt/scripts/ubuntu2404-make-openwrt-depends)
sudo ./remake -b s905x3 -k 6.1.10
```

## Cost and gotchas
A compatible box and, for local builds, Ubuntu 24.04 with sudo.
Default credentials `root` / `password` to be changed; back up the Android eMMC before installing.

## What it is not
Not the official OpenWrt project.
The kernel and u-boot come from external repositories, partly derived from unifreq's work.

## Alternatives
- unifreq/openwrt_packit: the community reference, recommended by the README.
- amlogic-s9xxx-armbian: if you want Armbian rather than a router.
- fnnas: if you want a NAS system.

## For you
Skip for work: this is network and hardware tinkering; for a small compute node, Armbian would be more relevant.
