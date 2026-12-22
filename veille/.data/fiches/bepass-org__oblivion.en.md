# bepass-org/oblivion

> **Unofficial Warp client** for Android, Windows and Linux, for getting around filtered networks.

## The problem
On censored or unstable networks, conventional VPN clients are blocked.

## What it actually does
MASQUE or WireGuard tunnel via Cloudflare Warp, TLS camouflage, Psiphon and Tor options, traffic rules and application exclusion. Flutter interface on a Rust core.

## How it is wired
```mermaid
flowchart TD
  UI["home_screen.dart"] --> PR["tunnel_providers.dart"]
  PR --> CH["tunnel_channel.dart"]
  CH --> KT["OblivionPlugin.kt"]
  KT --> V["AetherVpnService.kt"]
  CH --> R["lib.rs"]
  R --> SU["supervisor.rs"]
  SU --> T["tunnel.rs"]
```

## Trying it
```bash
git clone --recursive https://github.com/bepass-org/oblivion.git
tools/fetch-psiphon-servers.sh
flutter pub get
flutter build linux --release
```

## Cost and gotchas
On desktop, a local SOCKS5 proxy; full routing requires administrator rights. Building needs Flutter, Rust and Go. The Aether core is under AGPL-3.0.

## What it is not
Not a Cloudflare product. It does not guarantee anonymity, and its use may be regulated depending on the country.

## Alternatives
No alternative named in the README.

## For you
Skip: a personal networking tool, unrelated to data work.
