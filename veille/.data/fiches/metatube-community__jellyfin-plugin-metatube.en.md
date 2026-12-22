# metatube-community/jellyfin-plugin-metatube

> **Jellyfin and Emby extension** that completes movie and actor records.

## The problem
Personal media libraries lack titles, summaries, casts and posters.

## What it actually does
Providers query a MetaTube server through an API client.
Search, trailers, face-centred cropping, automatic translation and scheduled tasks.

## How it is wired
```mermaid
flowchart TD
  PL["Plugin.cs"] --> MP["MovieProvider.cs"]
  PL --> AP["ActorProvider.cs"]
  MP --> BP["BaseProvider.cs"]
  AP --> BP
  BP --> API["ApiClient.cs"]
  MP --> TR["TranslationEngine.cs"]
```

## Trying it
No documented command; installation is described in the wiki.

## Cost and gotchas
You need to deploy a separate MetaTube server. Only stable versions are supported.

## What it is not
Not a media server nor a source of videos.

## Alternatives
None named in the README.

## For you
A personal media library tool, of no professional interest.
