# mihonapp/mihon

> **Manga and comics reader** on Android, for readers managing a library.

## The problem
Following your series and their new chapters by hand is tedious.

## What it actually does
Reads local content with several reading modes.
Organises the library, schedules updates and makes backups.
Syncs with tracking services such as MyAnimeList or AniList.

## How it is wired
```mermaid
flowchart TD
  UI["Écrans"] --> D["Domaine Manga"]
  D --> DB["SQLDelight"]
  E["Extension System"] --> S["Source System"]
  S --> H["HTTP Client"]
  DL["Download System"] --> F["Fichiers"]
  T["Track System"] --> X["Services de suivi"]
```

## Trying it
No documented command: download the application.

## Cost and gotchas
Android 8.0 minimum. The legality of the content depends on the sources added by the user.

## What it is not
The application hosts no content and is not affiliated with any provider.

## Alternatives
No alternative named in the README.

## For you
Ignore: a reading hobby, unrelated to data, AI or MLOps.
