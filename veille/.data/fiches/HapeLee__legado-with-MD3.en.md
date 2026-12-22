# HapeLee/legado-with-MD3

> **An Android reading app** for local books and web content, a Material Design 3 redesign.

## The problem
The original Legado reader has a dated interface.
Reading both local files and web sources calls for a configurable tool.

## What it actually does
Reads TXT and EPUB, and web content according to rules the user imports.
Adds reading statistics, a manga mode, audiobooks, a tablet layout and gamepad support.
Migration from classic views to Jetpack Compose is in progress.

## How it is wired
```mermaid
flowchart TD
  user["Lecteur"] --> reader["ReadBookController.kt"]
  reader --> model["ReadBook.kt"]
  model --> db["AppDatabase.kt"]
  src["BookSourceRepository.kt"] --> web["Sites web"]
  user --> audio["BaseReadAloudService.kt"]
  audio --> tts["HttpReadAloudService.kt"]
```

## Trying it
No commands: releases are published on GitHub Releases and Telegram.

## Cost and gotchas
Free, under GPL-3.0; dynamic themes are unavailable before Android 12.
The README mentions possible statistics and crash reports (Firebase Crashlytics); the legality of imported rules is your responsibility.

## What it is not
It is not a book provider: no source is included.

## Alternatives
- gedoor/legado: the original project, if you want its official themes.
- Luoyacheng/legado: a variant with more extension functions.

## For you
Skip it: an Android reading app, unrelated to data or AI.
