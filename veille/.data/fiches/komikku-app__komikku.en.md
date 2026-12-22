# komikku-app/komikku

> Android **manga reader**, derived from TachiyomiSY and Mihon, with sources provided by extensions.

## The problem
Following manga across several sites without a unified library or reading tracking is tedious.

## What it actually does
Reads online or locally, with a configurable reader.
Syncs progress with MyAnimeList, AniList and other trackers.
Adds suggestions, hidden categories, entry merging and cover-based themes.
Local backups and scheduled library updates.

## How it is wired
```mermaid
flowchart TD
  APP["app"] --> PC["presentation-core"]
  APP --> DOM["domain"]
  DOM --> DATA["data"]
  DATA --> CORE["core/common"]
  DOM --> SAPI["source-api"]
  SAPI --> SLOC["source-local"]
  APP --> I18N["i18n"]
```

## Trying it
No documented command: download the latest release.

## Cost and gotchas
Free, Android 8.0 or later. Sources come from third-party extensions, some of them adult, and content rights are not guaranteed.

## What it is not
The app hosts no content and is not affiliated with any provider. It is not a legal library in itself.

## Alternatives
The README names no alternative with its repository; it cites Mihon, SY, J2K and Neko as sources.

## For you
Skip it: a reading hobby, nothing for data or AI.
