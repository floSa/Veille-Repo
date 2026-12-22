# KotatsuApp/Kotatsu

> **Android manga reader with online sources, abandoned under legal pressure.**

## The problem
Reading manga spread across many sites means juggling pages and adverts.
Progress gets lost.

## What it actually does
Searches more than 1200 sources, reads online or offline, imports CBZ files.
Manages favourites, history, bookmarks, synchronisation and tracking services (AniList, MyAnimeList, etc.).
Password or fingerprint protection.

## How it is wired
```mermaid
flowchart TD
  ROUT["AppRouter.kt"] --> REPO["MangaRepository.kt"]
  REPO --> NET["HttpClients.kt"]
  REPO --> DB["MangaDatabase.kt"]
  IMP["ImportService.kt"] --> LOC["LocalStorageManager.kt"]
  BR["BrowserActivity.kt"] --> NET
```

## Trying it
No command documented in the README.

## Cost and gotchas
Project stopped, after threats from Kakao Entertainment and Google's new installation policy.
Third-party sources may distribute content without the rights to it.

## What it is not
Not maintained software: the sources will stop working over time.
Not a content host, according to the authors.

## Alternatives
None cited in the README.

## For you
Skip: archived, unrelated to data, with a legal risk around the content.
