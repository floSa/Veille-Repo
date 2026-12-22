# YuanDevTeam/OneXray

> **Cross-platform Xray client** for phones and computers, with your own servers.

## The problem
Using Xray without an interface means writing the configuration by hand.

## What it actually does
It imports share links, Xray JSON and subscriptions, groups and tests the servers.
Smart or custom routing, and raw JSON.
Dart code, native bridges and the libXray library for the core.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> PAG["lib/pages"]
  PAG --> SRV["lib/service"]
  SRV --> COR["lib/core"]
  SRV --> PIG["pigeon/message.dart"]
  PIG --> SW["PacketTunnelProvider"]
  COR --> CH["libXray.h"]
```

## Trying it
No command in the README: go through the app stores, or the Linux packages and installers in the Releases.

## Cost and gotchas
Free, GPL-3.0. You provide the servers or subscription yourself.
The legality of using a proxy depends on the country.

## What it is not
It is not a VPN nor a server provider.

## Alternatives
None named in the README.

## For you
Skip it, as it is a personal network client unrelated to your job.
