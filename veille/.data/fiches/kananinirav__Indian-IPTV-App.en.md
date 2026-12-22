# kananinirav/Indian-IPTV-App

> **Android and Android TV app for watching live Indian channels via M3U streams.**

## The problem
Watching live Indian channels means gathering stream lists and a player suited to mobile or TV.

## What it actually does
A Flutter player that loads more than 500 channels from `data/streams.csv`, lists them, allows searching, then plays the chosen stream full screen. It hosts no content: all streams come from third parties. APKs are offered in the releases.

## How it is wired
```mermaid
flowchart TD
  CSV["data/streams.csv"] --> PROV["channels_provider.dart"]
  MOD["channel.dart"] --> PROV
  MAIN["lib/main.dart"] --> HOME["screens/home.dart"]
  HOME --> PROV
  HOME --> PLAYER["screens/player.dart"]
  PLAYER --> SRC["stream_source.dart"]
```

## Trying it
No documented command: the README points to downloading the mobile or Android TV APK from the releases.

## Cost and gotchas
Free. The legality and availability of third-party streams are not guaranteed; the README advises against publishing on the Play Store.

## What it is not
It is not a television service or a content provider. Nothing guarantees the streams stay active.

## Alternatives
None named in the README.

## For you
Skip it, since it is a consumer player with streams of uncertain origin, unrelated to data or MLOps work.
