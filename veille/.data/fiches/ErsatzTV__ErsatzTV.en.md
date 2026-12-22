# ErsatzTV/ErsatzTV

> **Self-hosted server** that turns a media library into TV channels with a programme guide.

## The problem
An on-demand library forces you to keep choosing; you lose the channel-surfing of television.

## What it actually does
Creates and schedules channels, broadcast over IPTV with EPG.
Connects to Plex, Jellyfin or Emby.
NVENC, QSV, VAAPI, AMF or VideoToolbox hardware transcoding.
Blazor interface, SQLite or MySQL database, streams produced via FFmpeg.

## How it is wired
```mermaid
flowchart TD
  WEB["ErsatzTV/Pages/"] --> APPL["ErsatzTV.Application"]
  SCAN["ErsatzTV.Scanner"] --> APPL
  APPL --> CORE["ErsatzTV.Core/Domain"]
  APPL --> DATA["Infrastructure/Data"]
  APPL --> PLEX["Infrastructure/Plex"]
  APPL --> SCH["Core/Scheduling"]
  SCH --> FF["ErsatzTV.FFmpeg"]
```

## Trying it
```bash
# Aucune commande documentée dans le README : voir ersatztv.org.
```

## Cost and gotchas
Free, Zlib licence. You need your own media and a server; a GPU helps transcoding without being mandatory.

## What it is not
Not a provider of content or real channels.
Not a replacement for Plex or Jellyfin, which it complements.

## Alternatives
No alternative named in the README.

## For you
Skip: a homelab hobby, unrelated to data or AI.
