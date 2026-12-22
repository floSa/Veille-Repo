# yichya/openwrt-xray

> **An OpenWrt package** of the Xray binary alone, for those who configure their proxy on a router.

## The problem
Getting an Xray binary compiled for your router's architecture, without an extra layer.

## What it actually does
Provides the binary for several platforms, without cgo or init script.
`update.sh` updates the version in the Makefile, which then builds the package.
Geographic data and the LuCI interface come from other packages.

## How it is wired
```mermaid
flowchart TD
  A["update.sh"] --> B["Makefile"]
  C["README.md"] --> B
  B --> D["Binaire Xray par plateforme"]
  D --> E["Paquet opkg"]
```

## Trying it
```bash
opkg install xray-geodata
```
No other command documented.

## Cost and gotchas
Free. With no startup script, the service has to be configured yourself.
No license declared on the package.

## What it is not
It is not a turnkey proxy: no service, no interface, no configuration.
The LuCI interface is in a separate repository.

## Alternatives
- yichya/luci-app-xray: adds the LuCI interface.
- yichya/openwrt-xray-geodata-cut: reduced geographic data.

## For you
Off topic for data and AI, it is home network administration; skip.
