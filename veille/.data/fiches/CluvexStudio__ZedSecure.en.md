# CluvexStudio/ZedSecure

> **A multi-engine VPN and proxy client for filtered networks, on mobile and desktop.**

## The problem
When a protocol is blocked, you have to switch applications and configuration.

## What it actually does
Bundles Xray, sing-box, Psiphon, Tor, DNS tunnels, OpenConnect and SSH.
Imports links, subscriptions and `.ovpn` files.
Tests servers, fails over on its own and lets you chain engines.
All engines on Android; the desktop has fewer.

## How it is wired
```mermaid
flowchart TD
  C["tools/cores.txt"] --> G["tools/get-cores.sh"]
  G --> A["app/src Android"]
  G --> D["desktop/src"]
  A --> S["shared/src"]
  D --> S
  B["build.gradle.kts"] --> A
```

## Trying it
```bash
./tools/get-cores.sh android     # or linux, linux-arm64, windows, windows-arm64, macos-arm64, macos-x86_64
./gradlew :app:assembleRelease
./gradlew :desktop:packageDeb
```

## Cost and gotchas
Free; apart from Psiphon and Tor, you need your own servers.
The macOS app is not notarized. A recent project, created in September 2026.

## What it is not
It is not a VPN provider.
Bypassing filtering may be illegal or forbidden by your employer's network policy.

## Alternatives
None named as a competitor in the README; SlipNet is cited there as a source of ideas.

## For you
Skip it at work, since carrying circumvention engines on a professional machine raises a compliance issue.
