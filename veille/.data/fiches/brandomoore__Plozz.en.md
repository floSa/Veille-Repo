# brandomoore/Plozz

> Media player for Apple TV, iPhone and iPad that merges Jellyfin, Plex, Emby and network shares.

## The problem
Your video library is spread across servers and network shares, with one app per source.

## What it actually does
Merges Jellyfin, Plex, Emby, Silo and SMB, WebDAV, NFS, SFTP or FTP shares into a single library. Plays audio and video, live TV (M3U, Xtream), offline downloads, dual subtitles, profiles and iCloud sync. Connects to Trakt, Last.fm, Seerr and others.

## How it is wired
```mermaid
flowchart LR
    A["Plozz : tvOS, iOS, iPadOS"] --> B["Jellyfin, Plex, Emby, Silo"]
    A --> C["Partages SMB, WebDAV, NFS"]
    A --> D["IPTV : M3U, Xtream"]
    A --> E["iCloud : synchronisation"]
    A --> F["Suivi : Trakt, Last.fm"]
```
Simplified diagram based on the sheet, no diagram provided.

## Trying it
No command documented in this README. Install "Plozz Player" on tvOS, iOS or iPadOS 18 or later, then connect a server, a share or an IPTV source.

## Cost and gotchas
Free, no ads. Sentry diagnostics are optional and off by default. Requires the Apple ecosystem (iOS 18+). The code is written with AI agents, according to the author. 189 open issues.

## What it is not
Provides no movies, music, channels or subscription. Multi-format support depends on your server; mobile music is in TestFlight.

## Alternatives
No alternative named in the README.

## For you
Ignore: a home media player on Apple devices, unrelated to data, AI or MLOps work.
