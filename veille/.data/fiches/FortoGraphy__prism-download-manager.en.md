# FortoGraphy/prism-download-manager

> Free download manager with parallel connections, supporting video, torrents and Hugging Face models.

## The problem
Downloading large files (models, videos) is slow on servers that throttle each connection, and restarts from scratch after an interruption.

## What it actually does
Splits each download into up to 32 connections and resumes after a crash. Handles HTTP(S), FTP, HLS, DASH and BitTorrent, video via yt-dlp and ffmpeg, and Hugging Face models with SHA-256 verification. An MCP server and a command line let agents start downloads, disabled by default.

## How it is wired
```mermaid
flowchart TD
  A["Interface React / Tauri"] --> B["commands.rs"]
  B --> C["prism-core (manager)"]
  C --> D["prism-engine (segmenté)"]
  C --> E["prism-video (ffmpeg)"]
  C --> F["prism-torrent"]
  G["Extension navigateur"] --> H["prism-native-host"]
  H --> C
```

## Trying it
```bash
git clone https://github.com/FortoGraphy/prism-download-manager
cd prism-download-manager
npm ci --prefix app && npm ci --prefix extension
npm run build --prefix extension
cd app && npm run tauri:build
```

## Cost and gotchas
Free, no account or telemetry according to the README. Installers are not signed: Windows and macOS show a warning. Downloading videos is subject to copyright: only take authorized content.

## What it is not
Not a sync client nor a scraping tool. The advertised performance comes from the author's benchmarks. Flatpak or Snap browsers do not integrate.

## Alternatives
aria2c: cited in the benchmarks, at comparable speed on a throttled server, but it gives up on a server that cuts connections.

## For you
Keep an eye on it: handy for fetching large model weights with resume and verification, but the project is young (October 2026) and maintained by a single person.
