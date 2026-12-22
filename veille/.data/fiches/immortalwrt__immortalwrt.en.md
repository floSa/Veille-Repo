# immortalwrt/immortalwrt

> **OpenWrt fork** for routers, with more devices, packages and optimizations.

## The problem
Vendor firmware is closed, and upstream OpenWrt refuses some modifications.

## What it actually does
Provides ready firmware images and a build system that compiles the cross toolchain, kernel and packages.
Feeds add packages, installed through opkg; LuCI provides the web interface.
The localization targets users in mainland China.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> TOOLS["tools/"]
  TOOLS --> TC["toolchain/"]
  TC --> LINUX["target/linux"]
  FEEDS["feeds.conf.default"] --> PKG["package/"]
  PKG --> IMG["scripts/ images"]
  LINUX --> IMG
```

## Trying it
```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make
```

## Cost and gotchas
At least 4 GB of RAM and 25 GB of disk, preferably Debian 11, never as root.
Default password is empty on `192.168.1.1`: change it immediately.

## What it is not
Not official OpenWrt: it includes hacks not accepted upstream, and flashing can brick a device.

## Alternatives
OpenWrt: the upstream, without these modifications.

## For you
Skip, because router firmware does not touch data or MLOps work.
