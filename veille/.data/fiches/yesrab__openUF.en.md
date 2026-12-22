# yesrab/openUF

> **A Lua daemon** that makes an OpenWrt access point appear in a UniFi controller.

## The problem
A UniFi controller only manages Ubiquiti hardware.
OpenWrt routers remain administered separately.

## What it actually does
The access point announces itself, is adopted in one click and receives WiFi networks, VLANs and radio settings.
The configuration is translated to UCI according to the hardware profile.
Reports clients and statistics, with roaming to real UniFi APs through a plugin.

## How it is wired
```mermaid
flowchart TD
  S["setup.sh"] --> I["openuf/etc/init.d/openuf"]
  I --> INF["openuf/inform.lua"]
  A["openuf/announce.lua"] --> INF
  INF --> C["openuf/crypto.lua"]
  INF --> N["openuf/netconfig.lua"]
  N --> M["openuf/modelmap/"]
```

## Trying it
```bash
wget -qO- https://raw.githubusercontent.com/yesrab/openUF/main/setup.sh | sh
openuf deps --install
```

## Cost and gotchas
16 MB of flash minimum and full `wpad`; the installer removes the router role (WAN, DHCP, firewall).
The script is run directly from the internet: read it first.

## What it is not
No gateway or switch emulation.
Several features taken from upstream (WPA-Enterprise, Hotspot 2.0) are not tested on this code.

## Alternatives
- jonasevcik/openUF: the original project this one is forked from.
- antoniocosta/unifi-openwrt: a Go daemon with the same goal.

## For you
Skip on the work side: a home network project, no data or AI value.
