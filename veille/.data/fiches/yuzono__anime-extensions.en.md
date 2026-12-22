# yuzono/anime-extensions

> Catalog of source extensions for the Android anime players Anikku and Aniyomi.

## The problem
These players have no sources by default: you need extensions that query the websites.

## What it actually does
Each extension browses and searches a site, then fetches details, episodes and video links.
Shared libraries cover networking, video extraction and M3U8 proxying.
Includes integrations such as Stremio.

## How it is wired
```mermaid
flowchart TD
  APP["Anikku ou Aniyomi"] --> SRC["src/all"]
  APP --> MS["lib-multisrc"]
  SRC --> EX["lib extracteurs"]
  EX --> HOST["Hébergeurs vidéo"]
  MS --> NET["core/network"]
  APP --> ST["stremio/AddonManager.kt"]
```

## Trying it
No command documented: add the repository URL in the application.

## Cost and gotchas
The sources come from third-party sites unrelated to the project: check legality. Volunteer fixes, nearly 290 open issues.

## What it is not
It is not the application, nor a content provider.

## Alternatives
No alternative named in the README.

## For you
Skip it: leisure extensions with a legal risk, outside your field.
