# KaringX/karing

> **Flutter interface** for the sing-box proxy core, on mobile and computer.

## The problem
Configuring sing-box and its routing rules by hand on several devices is tedious.

## What it actually does
It imports Clash, V2Ray, sing-box and Shadowsocks profiles or subscriptions.
Built-in routing rules pick the nodes, with a beginner mode.
Synchronisation goes through iCloud, local network, WebDAV or ZIP.
The tunnel is run by each platform's native code.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> HS["home_screen.dart"]
  HS --> BIZ["app/modules/biz.dart"]
  BIZ --> ST["local_storage"]
  BIZ --> RU["assets/datas"]
  BIZ --> AN["MainChannelManager.kt"]
  BIZ --> IOS["PacketTunnelProvider.swift"]
```

## Trying it
```bash
brew install karing
```

## Cost and gotchas
The application provides no nodes: a subscription is required. The README advertises paid VPN providers.

## What it is not
Not a VPN service.
Support for `clash.meta` is only partial.

## Alternatives
No alternative named in the README.

## For you
Skip: a proxy client has no data or AI use, and its licence needs clarifying.
