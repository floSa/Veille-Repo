# sudiptacmd/homedroid

> Turns an old Android phone into a home server: Jellyfin, NAS, Immich, local AI, no root.

## The problem
An old phone sleeps in a drawer while you pay for a PC running around the clock to host files, media or photo backups.

## What it actually does
An APK that runs services inside an Alpine Linux (PRoot): web dashboard (port 8800), SSH/SFTP, Caddy, Jellyfin, Immich, qBittorrent, Home Assistant, llama.cpp with an OpenAI-compatible API, AdGuard, Syncthing, Vaultwarden, n8n, Minecraft and dozens of other modules. Remote access through Tailscale or Cloudflare Tunnel. Root features are optional. A Rust desktop companion acts as a wireless webcam and a button pad.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart TD
  A[APK Homedroid] --> B[Alpine PRoot]
  B --> C[Tableau de bord 8800]
  B --> D[Modules Jellyfin Immich etc.]
  A --> E[Tailscale ou Cloudflare Tunnel]
  A --> F[Homedroid Desktop Rust]
  C --> G[MCP désactivé par défaut]
```

## Trying it
```bash
adb install homedroid-1.3.0-arm64-v8a.apk
ssh -p 8022 <phone-ip>
sftp -P 8022 <phone-ip>
```

## Cost and gotchas
Free. Android 8+, 64-bit for Immich, Home Assistant, Jellyfin and llama.cpp; count on 6 GB of RAM for Immich or a local model. The LAN address is HTTP. Watch heat and battery. The README mentions both 1.3.0 and 2.0.1.

## What it is not
Not a production platform: a phone is limited in RAM, cooling and flash storage. Local AI stays confined to small models.

## Alternatives
No alternative cited in the README.

## For you
Ignore for your job: it is a home tinkering project, useful only if you want a homelab on an old phone.
