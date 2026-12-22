# guozhigq/pilipala

> **Unofficial Flutter mobile client for BiliBili, on Android and iOS.**

## The problem
The official BiliBili application does not suit those who want a free and leaner client.

## What it actually does
Recommendations, live, series, rankings, playback with gestures, speed, subtitles and danmaku, search, comments and account management. The APIs were collected from the official site.

## How it is wired
```mermaid
flowchart TD
  P["lib/pages"] --> C["controller.dart"]
  C --> H["lib/http"]
  H --> M["lib/models"]
  H --> API["API BiliBili"]
  P --> PL["lib/plugin"]
```

## Trying it
No documented command; download from the Releases or F-Droid.

## Cost and gotchas
Archived repository: any change to the BiliBili API can break the application with no fix.

## What it is not
Not an official product nor a way to unlock content. Desktop and tablet versions are not targeted.

## Alternatives
None named in the README.

## For you
Frozen project with no link to data, to be set aside.
