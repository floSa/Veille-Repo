# eamonxg/luci-theme-aurora

> **Modern theme** for LuCI, the administration interface of OpenWrt routers.

## The problem
The original LuCI interface is dated and awkward on mobile.

## What it actually does
Offers a responsive layout, light and dark modes, a command palette and installation as a PWA.
Switches pages without a full reload on compatible browsers, about 67% faster in the median according to the author's measurements.
A companion package configures colors and navigation.

## How it is wired
```mermaid
flowchart TD
  CSS["main.css"] --> VC["vite.config.ts"]
  VC --> OUT["luci-static/aurora"]
  MJS["menu-aurora.js"] --> RT["router-aurora.js"]
  OUT --> HD["header.ut"]
  RT --> HD
  MK["Makefile"] --> UCI["uci-defaults"]
```

## Trying it
```sh
wget -qO- https://openwrt.eamonxg.fun/install.sh | sh
```

## Cost and gotchas
OpenWrt 23.05.0 minimum. The remote script runs on the router and adds a third-party feed. The `apk` route uses `--allow-untrusted`.

## What it is not
Not a firmware or a network feature: only the appearance. Old browsers are not supported.

## Alternatives
- luci-theme-footstrap: source of inspiration for navigation without reload.

## For you
Skip it: comfort for a personal router, unrelated to data.
