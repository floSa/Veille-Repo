# fanchmwrt/fanchmwrt

> **OpenWrt-derived router system with firewall and parental control.**

## The problem
OpenWrt alone does not provide out of the box the firewall and parental control features this project adds.

## What it actually does
A fork of OpenWrt that includes firewall features.
Ready-to-flash firmware is offered for several devices on the project site.
Building for other models follows the OpenWrt procedure.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> TLS["tools"]
  TLS --> TC["toolchain/gcc"]
  FEED["feeds.conf.default"] --> PKG["package/network"]
  MK --> PKG
  PKG --> KER["package/kernel"]
  MK --> TGT["target/linux"]
```

## Trying it
```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make
```

## Cost and gotchas
Free, Ubuntu 22 recommended with the OpenWrt build toolchain. The parental control code is reserved for personal use: forbidden in a commercial router or on behalf of a company.

## What it is not
It is not a project you can freely reuse in a product. The "enterprise" adjective in the README is not backed by any documentation here.

## Alternatives
- openwrt/openwrt: the upstream project, without the additions or their restrictions.

## For you
Ignore it, since it is home network infrastructure with licence restrictions.
