# getlantern/lantern

> **Anti-censorship application** giving access to the blocked internet, on desktop and mobile.

## The problem
In some countries, sites and services are inaccessible without a circumvention tool.

## What it actually does
Establishes a VPN tunnel from Android, iOS, macOS, Windows and Linux clients.
A shared Go core handles the tunnel, app selection, private servers and logs.
Several download links provide redundancy.

## How it is wired
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> VPN["LanternVpnService.kt"]
  VPN --> MOB["lantern-core/mobile/mobile.go"]
  MOB --> CORE["lantern-core/core.go"]
  CORE --> TUN["vpn_tunnel.go"]
  CORE --> PS["private-server/server.go"]
  CORE --> APPS["apps/apps.go"]
```

## Trying it
No documented command: download through the README links.

## Cost and gotchas
Application free to download; a paid offer is likely but not described in the README. macOS 10.15 and 11 are limited to old versions that are no longer updated.

## What it is not
Not a guaranteed anonymity tool.
Not a library to integrate into your projects.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is a consumer anti-censorship tool, unrelated to your pipelines.
