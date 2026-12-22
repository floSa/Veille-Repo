# vernesong/OpenClash

> **Mihomo proxy client** with a LuCI interface, for owners of OpenWrt routers.

## The problem
Configuring a rule-based proxy on a router by hand is laborious.
Otherwise each device would have to be set up separately.

## What it actually does
Installs the Mihomo (Clash) client on OpenWrt with a LuCI web interface.
Handles Shadowsocks, ShadowsocksR, VMess, Trojan, Snell and a rule-based routing policy.
Includes third-party control dashboards and an editor.

## How it is wired
```mermaid
flowchart TD
  M["luci-app-openclash/Makefile"] --> L["luasrc interface LuCI"]
  M --> R["root fichiers déployés"]
  PO["po traductions"] --> T2["tools/po2lmo"]
  T2 --> L
  T3["tools/codemirror"] --> R
```

## Trying it
```bash
make package/luci-app-openclash/luci-app-openclash/compile V=99
make menuconfig
```

## Cost and gotchas
An OpenWrt router is mandatory, with many system dependencies, including ruby and kernel modules.
The IPK and APK packages can also be downloaded directly. Documentation is mostly in Chinese.

## What it is not
Not a proxy service: you have to bring your own servers.
Not usable outside OpenWrt.

## Alternatives
No alternative named in the README.

## For you
Skip: home network configuration, outside the scope of data and MLOps.
