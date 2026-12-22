# kieraneglin/pinchflat

> **Self-hosted application** that automatically downloads YouTube channels and playlists for a media centre.

## The problem
Following and archiving channels by hand with yt-dlp is tedious and misses videos.

## What it actually does
You define rules per channel or playlist, the application checks periodically and downloads to disk.
Configurable naming, RSS feeds for podcasts, SponsorBlock, Apprise notifications, deletion of old files.
Phoenix web interface with an SQLite database; no built-in playback designed for viewing.

## How it is wired
```mermaid
flowchart TD
  web["lib/pinchflat_web"] --> src["pinchflat/sources"]
  src --> fast["fast_indexing"]
  src --> slow["slow_indexing"]
  fast --> dl["downloading"]
  slow --> dl
  dl --> ytdlp["pinchflat/yt_dlp"]
  dl --> notif["lifecycle/notifications"]
```

## Trying it
```bash
docker pull ghcr.io/kieraneglin/pinchflat:latest
docker run \
  -e TZ=America/New_York \
  -p 8945:8945 \
  -v /host/path/to/config:/config \
  -v /host/path/to/downloads:/downloads \
  ghcr.io/kieraneglin/pinchflat:latest
```

## Cost and gotchas
The mounted folders must be writable. SQLite in WAL mode handles network shares poorly; changing the mode on an existing database can lose data.

## What it is not
It is not a video player. The author guarantees neither stability nor compatibility between updates.
Last push in December 2025 for a tool that depends on YouTube: to be watched.

## Alternatives
Tube Archivist: another YouTube archiver cited by the README.
ytdl-sub: alternative cited by the README.
TubeSync: alternative cited by the README.

## For you
Skip: a media leisure tool, no value for data or AI work.
