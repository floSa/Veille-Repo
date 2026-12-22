# libre-tube/LibreTube

> **Privacy-focused YouTube client for Android.**

## The problem
The official app collects a lot of usage data and shows advertising.

## What it actually does
Search, playback, subscriptions, playlists, downloads and background playback, with no ads or tracking. Extraction via NewPipe or Piped; SponsorBlock, DeArrow and dislikes optional.

## How it is wired
```mermaid
flowchart TD
  M["MainActivity.kt"] --> R["MediaServiceRepository"]
  R --> NP["NewPipeMediaServiceRepository"]
  R --> PI["PipedMediaServiceRepository"]
  P["OnlinePlayerService.kt"] --> R
  D["DownloadService.kt"] --> DB["AppDatabase.kt"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Free. The chosen Piped instance has its own data policy, and a change on YouTube's side can break extraction.

## What it is not
Not an official product; YouTube is the only source, and anonymity is not guaranteed.

## Alternatives
- NewPipe: also covers SoundCloud, PeerTube and Bandcamp.

## For you
Personal use, of no interest for data or AI work.
