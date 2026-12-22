# GeorgeXie2333/usque-app

> Unofficial **client** for Cloudflare WARP services, with VPN and proxies, for desktop and Android.

## The problem
Connecting to WARP without the official client, with fine-grained routing, local proxies or a chained exit, means assembling several tools.

## What it actually does
Flutter interface and Rust engine speaking MASQUE over HTTP/3 with HTTP/2 fallback. Offers system VPN, SOCKS5 and HTTP proxy over a single connection. Lets you chain an OpenVPN, WireGuard or proxy exit, define DIRECT, REJECT or PROXY rules and encrypted DNS. Local diagnostics without telemetry.

## How it is wired
```mermaid
flowchart TD
  GUI["apps/usque_gui"] --> AG["crates/usque-agent"]
  GUI --> AND["crates/usque-android"]
  AG --> ENG["crates/usque-engine"]
  AND --> ENG
  ENG --> TRA["crates/usque-transport MASQUE"]
  ENG --> CORE["crates/usque-core"]
  TRA --> CORE
```

## Trying it
No documented command: download the package from GitHub Releases, check its SHA-256, then register a WARP account in the application.

## Cost and gotchas
WARP free, WARP+ with a licence. Self-signed certificates (macOS not notarised), and configuration migrations are not reversible.

## What it is not
Neither affiliated with nor approved by Cloudflare. No bandwidth aggregation, and the Android Kill Switch does not protect if the VPN process dies.

## Alternatives
usque: the upstream command-line tool, whose `config.json` is compatible.

## For you
Skip: a personal networking client, unrelated to data or MLOps, and dependent on a third-party service that is not a partner.
