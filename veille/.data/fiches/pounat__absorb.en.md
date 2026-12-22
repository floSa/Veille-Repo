# pounat/absorb

> **Card-based mobile audiobookshelf client, for listening to your self-hosted audiobooks and podcasts.**

## The problem
A personal audiobook server needs a comfortable mobile client that works offline and in the car.

## What it actually does
Connects to an audiobookshelf server, syncs progress and downloads for offline listening.
Offers an equalizer, sleep timer, chapters, Android Auto, CarPlay and Chromecast.
Handles multiple accounts, OIDC and server administration.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> SCR["lib/screens"]
  SCR --> SVC["lib/services"]
  SVC --> AS["packages/audio_service"]
  SVC --> CC["packages/flutter_chrome_cast"]
  SVC --> WH["packages/whisper_ggml_plus"]
  AS --> AND["android/app"]
```

## Trying it
No documented command: install via Google Play, App Store, TestFlight or the APKs from GitHub releases.

## Cost and gotchas
Free, but you need your own audiobookshelf server. Android 7 or iOS 16 minimum. The GitHub version requires enabling unknown sources for Android Auto.

## What it is not
It is neither a server nor a book catalog. Some features remain Android-only. The author states that development is AI-assisted, with every change reviewed.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is a personal listening client, unrelated to data or MLOps.
