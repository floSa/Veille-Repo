# quran/quran_android

> **Android application** for reading the Quran in Madani format, for its readers.

## The problem
Reading, listening to and following the Quranic text on mobile, with translations.

## What it actually does
Displays the pages of the Quran, with audio, translations and tafsir from cited sources.
Bookmarks, synchronization and downloads are separate modules.
The code also aims to be a reference for other developers.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> SY["feature/sync"]
  APP --> AB["feature/ayahbookmark"]
  APP --> PM["pages/madani"]
  SY --> DA["common/data"]
  AB --> BK["common/bookmark"]
  APP --> QL["feature/qarilist"]
  QL --> AU["common/audio"]
```

## Trying it
```bash
./gradlew assembleMadaniDebug
```
Or install from Google Play, IzzyOnDroid or the Releases.

## Cost and gotchas
Free, GPL-3.0. The data has its own licenses, often CC BY-NC-ND.
The servers are funded by volunteers: the authors ask for non-profit use.

## What it is not
Not a freely reusable corpus.
Not an app to monetize.

## Alternatives
None named in the README.

## For you
Skip for data / AI: the data licenses block reuse as a corpus without verification.
