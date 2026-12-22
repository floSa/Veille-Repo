# throneproj/Throne

> **Cross-platform desktop proxy client in Qt, powered by sing-box, with profiles and subscriptions.**

## The problem
Configuring sing-box by hand, with its profiles, subscriptions and routing rules, is tedious.

## What it actually does
Manages profiles and subscriptions and routes traffic according to rules.
Works as a system proxy or Tun VPN, or headless (service or container) with `thronectl`.
Reads share links, sing-box JSON and the v2rayN format, with limited support for Shadowsocks and Clash.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.cpp"] --> UI["src/ui"]
  UI --> CFG["src/configs"]
  CFG --> DB["src/database SQLite"]
  CFG --> PROTO["libcore.proto"]
  PROTO --> CORE["core/main.go"]
  CORE --> INT["core/internal sing-box"]
```

## Trying it
```bash
brew install --cask throneproj/tap/throne
```

## Cost and gotchas
Free under GPL-3.0, but you need your own server or proxy subscription.
On macOS, the application is not signed: remove the quarantine and place it in `/Applications`.

## What it is not
Not a proxy or VPN provider: only a client.
Tun mode requires privilege elevation.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you personally need a proxy: unrelated to data or MLOps.
