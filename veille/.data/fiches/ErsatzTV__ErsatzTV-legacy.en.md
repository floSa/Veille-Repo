# ErsatzTV/ErsatzTV-legacy

> **Twin tree of ErsatzTV**, a server for personal TV channels built from a media library.

## The problem
Recreating a continuous, scheduled broadcast from your own files.

## What it actually does
Same server as ErsatzTV: scheduled channels, IPTV and EPG.
Plex, Jellyfin, Emby integration; music and subtitles.
Blazor pages, Application and Core layers, SQLite or MySQL, streams via FFmpeg.
The README is identical to that of the main repository.

## How it is wired
```mermaid
flowchart TD
  WEB["ErsatzTV/Pages/"] --> APPL["Application/Playouts"]
  SRV["ErsatzTV/Services/"] --> APPL
  APPL --> CORE["Core/Domain"]
  APPL --> DATA["Infrastructure/Data"]
  APPL --> JF["Infrastructure/Jellyfin"]
  APPL --> SCH["Core/Scheduling"]
  SCH --> FF["ErsatzTV.FFmpeg/Decoder"]
```

## Trying it
```bash
# Aucune commande documentée dans le README : voir ersatztv.org.
```

## Cost and gotchas
Free, Zlib licence, with your own media and a server.
The name "legacy" suggests checking which repository is maintained; the README does not say.

## What it is not
Not a distinct product: it is the duplicate of ErsatzTV.

## Alternatives
No alternative named in the README.

## For you
Skip: duplicate of a hobby tool, of no interest to a data profile.
