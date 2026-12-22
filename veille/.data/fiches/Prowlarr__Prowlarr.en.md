# Prowlarr/Prowlarr

> **Torrent and Usenet indexer manager for the media library applications of the arr family.**

## The problem
Configuring the same indexers in each media library application is repetitive.

## What it actually does
Centralizes Usenet indexers and torrent trackers, with custom YML definitions.
Syncs the configuration to Sonarr, Radarr, Lidarr, Readarr and Mylar3.
Tracks history, statistics and health, and pushes to download clients.

## How it is wired
```mermaid
flowchart TD
  UI["React SPA"] --> API["API ASP.NET Core"]
  API --> CORE["NzbDrone.Core"]
  CORE --> DB[("SQLite ou Postgres")]
  CORE --> IDX["Indexeurs externes"]
  CORE --> PVR["Applications PVR"]
  CORE --> HUB["SignalR Hub"]
  HUB --> UI
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free software under GPL-3.0; the indexers and the Usenet service may be paid or require an account.

## What it is not
Not a download client, nor a source of content.
The legality of what you download remains the user's responsibility.

## Alternatives
No alternative named in the README.

## For you
Skip: a home media library tool, with nothing to offer data or MLOps.
