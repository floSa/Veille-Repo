# openwrt/packages

> **Community repository of build recipes** for packages for the OpenWrt router system.

## The problem
Porting applications and libraries to a router yourself requires repeated patches and tweaks.

## What it actually does
Each folder contains a `Makefile`, options and patches.
The feed layers on top of the OpenWrt buildroot; precompiled packages are installed with opkg.
Categories: networking, administration, languages, libraries, multimedia, sound, kernel.

## How it is wired
```mermaid
flowchart TD
  RD["CONTRIBUTING.md"] --> NET["net/"]
  NET --> LIBS["libs/"]
  ADM["admin/"] --> LIBS
  LANG["lang/"] --> LIBS
  DEV["devel/"] --> LANG
  MM["multimedia/"] --> LIBS
  KER["kernel/"] --> NET
```

## Trying it
```bash
./scripts/feeds update packages
./scripts/feeds install -a -p packages
```

## Cost and gotchas
Assumes an OpenWrt buildroot is already installed. More than a thousand open issues in the catalogue.

## What it is not
Not the OpenWrt system itself, only a package feed.
Quality depends on the maintainers of each package.

## Alternatives
None named in the README.

## For you
Only useful if you deploy inference or data collection on a router, which is rare.
