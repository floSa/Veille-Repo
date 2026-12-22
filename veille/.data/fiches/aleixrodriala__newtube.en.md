# aleixrodriala/newtube

> **Unofficial YouTube client** for Android phones, built on the SmartTube engine.

## The problem
SmartTube targets television, not the phone.
The official app does not offer everything in the background or offline without a subscription.

## What it actually does
Account sign-in by code, background playback, picture-in-picture and offline saving up to 1080p.
SponsorBlock, DeArrow and estimated dislikes are built in; no Shorts.
Playback on the TV via SmartTube or Chromecast.

## How it is wired
```mermaid
flowchart TD
  STV["smarttubetv/src"] --> COM["common/src"]
  STV --> SABR["sabr-media3"]
  STV --> DTP["doubletapplayerview-media3"]
  COM --> SABR
  NB["tools/netbench"] --> COM
  MB["macrobenchmark"] --> STV
```

## Trying it
```bash
apksigner verify --print-certs .apk
gh attestation verify .apk -R aleixrodriala/newtube
```

## Cost and gotchas
Android 7.0 or later, installation outside Google Play.
YouTube may refuse a video or an account; using a third-party client is at your own risk.

## What it is not
It is not endorsed by the SmartTube developer.
Builds are not yet reproducible.

## Alternatives
- SmartTube: for an Android TV.
- SmarterTube: another port of SmartTube to phones, worth comparing.
- NewPipe: without signing in to a Google account.

## For you
Skip for work: a personal video playback app, nothing for data.
