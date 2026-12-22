# Mygod/VPNHotspot

> **Rooted Android app** that shares the VPN connection through a hotspot or repeater.

## The problem
Some devices, such as a Chromecast, cannot use a VPN.

## What it actually does
Shares the phone's VPN through a hotspot or Wi-Fi repeater.
Identifies, monitors and blocks connected clients.
A native Rust daemon handles routing, DNS and NAT.
Cleans up its rules on stop or reboot.

## How it is wired
```mermaid
flowchart TD
  GR["build.gradle.kts"] --> APP["mobile/src"]
  APP --> ROOM["mobile/schemas"]
  APP --> D["vpnhotspotd"]
  CG[".cargo/config.toml"] --> D
  AOSP["external/aosp"] --> D
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free (Apache-2.0). Root is mandatory; some features require installation as a system app. Depends on private Android APIs that are likely to break.

## What it is not
It is not a VPN: it shares the one you already have.
Circumventing tethering limits may breach your mobile plan.

## Alternatives
None named in the README.

## For you
Skip it: a network tool for a rooted phone, outside the data and MLOps scope.
