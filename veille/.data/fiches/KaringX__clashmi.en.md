# KaringX/clashmi

> **Flutter interface for the mihomo proxy**, on mobile and desktop, for users of proxy subscriptions.

## The problem
The mihomo core is configured in YAML and offers no comfortable interface on a phone.

## What it actually does
Embeds the mihomo core and a zashboard web panel.
The screens drive the profiles, which talk to the core's HTTP API; `vpn_service.dart` activates the tunnel through each platform's native code.
Available on iOS, macOS, Android, Windows and Linux.

## How it is wired
```mermaid
flowchart TD
  SCR["home_screen.dart"] --> MOD["profile_manager.dart"]
  MOD --> CLASH["clash_http_api.dart"]
  SCR --> VPN["vpn_service.dart"]
  VPN --> AND["Android Kotlin"]
  VPN --> IOS["PacketTunnelProvider.swift"]
  IOS --> CORE["noyau mihomo"]
  CLASH --> CORE
```

## Trying it
```bash
brew install clash-mi
```

## Cost and gotchas
The application is free, but you need a subscription or your own proxy server.
The README displays advertising for third-party providers, to be judged with caution. Download only from the official site or the releases.

## What it is not
It is not a VPN service: no server is included.
Documentation mostly in Chinese.

## Alternatives
- MetaCubeX/mihomo: the core alone, if an interface is not needed.

## For you
Skip: a personal networking tool, with no role in a data or MLOps pipeline.
