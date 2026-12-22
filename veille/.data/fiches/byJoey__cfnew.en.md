# byJoey/cfnew

> **Proxy relay** on Cloudflare Workers, driven by an external panel, for personal use.

## The problem
Self-hosting a proxy requires a server and generating client subscriptions by hand.

## What it actually does
A single `_worker.js` accepts VLESS WebSocket, Trojan WebSocket and VLESS XHTTP.
It exits directly or through ProxyIP, SOCKS5 or HTTP(S).
The console, subscriptions and address selection are moved into a separate panel.
Configuration is persisted in KV if one is bound.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> WK["_worker.js"]
  VR["docs/variables.md"] --> WK
  RL["docs/releases/2026.10.17.2.md"] --> PK["scripts/package-release.py"]
  PK --> WK
  PK --> ZP["Pages.zip et SHA256SUMS"]
```

## Trying it
```bash
python3 scripts/package-release.py --output dist --tag v2026.10.17.2
```
This command packages a release; deployment is done by uploading `Pages.zip` to the Cloudflare console.

## Cost and gotchas
Cloudflare account required. The free CPU protection cuts connections beyond 384 KiB or 96 blocks.
The UUID acts as a password. Legality and the platform's terms need checking.

## What it is not
Not a full VPN: neither general UDP nor QUIC.
The panel and its rules live in another repository, with their own license.

## Alternatives
- cfnew-panel: the companion panel, to self-host rather than using the public instance.

## For you
Skip: with no declared license and no data or AI use, the usage risk outweighs the interest.
