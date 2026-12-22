# TRaSH-Guides/Guides

> **Configuration guides for Radarr, Sonarr and media tools, for home servers.**

## The problem
Setting up quality profiles, download clients and the folder tree of a media server is confusing.

## What it actually does
It documents Radarr, Sonarr, Prowlarr, download clients and media servers.
It describes a folder structure compatible with hard links.
Reusable JSON definitions are provided, with schemas.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> SITE["docs/index.md"]
  SITE --> RAD["docs/Radarr"]
  SITE --> SON["docs/Sonarr"]
  SITE --> FOLD["File-and-Folder-Structure"]
  SCH["schemas/specs"] -.-> JSON["docs/json/radarr"]
  SITE --> JSON
```

## Trying it
No documented command: see trash-guides.info.

## Cost and gotchas
Free; support goes through Discord, not issues.

## What it is not
Not software and not a source of media content. The legality of downloads remains your responsibility.

## Alternatives
No alternative named in the README.

## For you
Skip it, it is a home server hobby unrelated to your job.
