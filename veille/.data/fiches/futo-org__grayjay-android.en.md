# futo-org/grayjay-android

> Android **player** bringing together several video platforms through installable JavaScript sources.

## The problem
Each platform imposes its own app, subscriptions and recommendations.

## What it actually does
Search across several sources at once, subscription feeds, playlists, offline download and casting to a big screen. The sources are community plugins, with sign-in possible.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> AAR["ffmpeg-kit.aar"]
  A --> N["native/adb"]
  A --> P["plugins sources JavaScript"]
  R["build-playstore.sh"] --> A
  S["sign-all-sources.sh"] --> D["deploy-stable.sh"]
```

## Trying it
```bash
git submodule update --init --recursive
```
Then build in Android Studio.

## Cost and gotchas
998 open issues. Non-standard license to read before any reuse; some platforms require a subscription.

## What it is not
Hosts no videos. Third-party sources can stop working at any time.

## Alternatives
not documented

## For you
Skip it: leisure use, no contribution to data or MLOps work.
