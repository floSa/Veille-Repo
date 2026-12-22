# TortugaPower/BookPlayer

> **Audiobook player** for iPhone and Apple Watch, aimed at listeners who have their own files.

## The problem
Audio files imported on iOS are awkward to manage: no resume, no chapters, no progress tracking.

## What it actually does
Imports via AirDrop, Files, iTunes sharing, AudiobookShelf or Jellyfin.
Organises into folders and playlists, handles chapters, speed, sleep timer and smart rewind.
The Pro version adds cloud sync and standalone listening on Apple Watch.

## How it is wired
```mermaid
flowchart TD
  BP["BookPlayer app iPhone"] --> PLY["Shared/Player AVPlayerEngine"]
  WATCH["BookPlayerWatch"] --> PLY
  BP --> CD["Shared/CoreData"]
  WID["BookPlayerWidgets"] --> CD
  BP --> SVC["Shared/Services"]
  SHARE["BookPlayerShareExtension"] --> SVC
  SVC --> INT["Shared/Integrations"]
```

## Trying it
No installation or build command is documented in the README.

## Cost and gotchas
Free app, Pro features through in-app purchase (RevenueCat). Sentry is used for crash reports.

## What it is not
Not an audiobook store: you bring your own files.
Cloud sync is not part of the free offer.

## Alternatives
No alternative named in the README.

## For you
Skip on the data and AI side: it is a consumer iOS app, with no link to data processing or model deployment.
