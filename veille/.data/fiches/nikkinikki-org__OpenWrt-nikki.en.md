# nikkinikki-org/OpenWrt-nikki

> **Transparent proxy** based on Mihomo, packaged for OpenWrt routers.

## The problem
Configuring a transparent proxy on a router means managing routing and nftables rules by hand.

## What it actually does
Merges the profile with `mixin.yaml`, launches mihomo, sets the routing and nftables rules.
Redirect, TPROXY or TUN over IPv4 and IPv6, access control, scheduled restart.
LuCI interface with a profile editor.

## How it is wired
```mermaid
flowchart TD
  feed["feed.sh"] --> pkg["nikki/Makefile"]
  install["install.sh"] --> pkg
  core["mihomo-meta/Makefile"] --> pkg
  pkg --> files["nikki/files mixin.yaml"]
  pkg --> luci["luci-app-nikki"]
```

## Trying it
```bash
wget -O - https://github.com/nikkinikki-org/OpenWrt-nikki/raw/refs/heads/main/feed.sh | ash
opkg install nikki
opkg install luci-app-nikki
```

## Cost and gotchas
OpenWrt router 24.10 or later, kernel 5.13 and firewall4. The scripts are run straight from the network: read them first.

## What it is not
It is not a VPN service: no server or profile is provided.
The use of proxies may be regulated depending on the country or company network.

## Alternatives
None named in the README.

## For you
Skip it: router administration, unrelated to data or AI.
