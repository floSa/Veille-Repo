# istoreos/istoreos

> **Entry-level router and NAS system derived from OpenWrt, for embedded hardware.**

## The problem
Vendor firmware limits packages, and raw OpenWrt remains hard to turn into a small NAS.

## What it actually does
OpenWrt fork adapted to several platforms after iterations on ARS2. The build system compiles the cross toolchain, packages and Linux targets to produce images, with packages managed by `opkg` and a LuCI interface.

## How it is wired
```mermaid
flowchart TD
  mk["Makefile"] --> cfg["Config.in"]
  cfg --> tools["tools"]
  tools --> tc["toolchain"]
  tc --> pkg["package"]
  tc --> tgt["target/linux"]
  pkg --> img["target/imagebuilder"]
  tgt --> img
```

## Trying it
```bash
./scripts/feeds update -a
./scripts/feeds install -a
make menuconfig
make
```

## Cost and gotchas
Case-sensitive Linux, BSD or macOS system and many build tools. Hardware to provide. License to be checked; the README is mostly OpenWrt's.

## What it is not
Not software to install on a workstation, and little documented in this repository beyond OpenWrt. 773 open issues.

## Alternatives
- OpenWrt: the original base, better documented.

## For you
Skip: this is home infrastructure, unrelated to model deployment.
