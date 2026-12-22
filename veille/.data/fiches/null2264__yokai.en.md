# null2264/yokai

> **Android manga reader**, a personal variant of Tachiyomi and Mihon.

## The problem
The author wanted their own additions and to explore technologies the original app would not have accepted.

## What it actually does
Reads local or downloaded manga, with several reading modes, categories, AniList or MyAnimeList tracking, backups and an NSFW filter. The code is split into Gradle modules and content sources go through extensions.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> B["presentation/core"]
  A --> C["domain/src"]
  C --> D["data/src"]
  D --> E["source/api"]
  A --> F["core/main"]
  F --> G["core/archive"]
```

## Trying it
No command documented: download the APK.

## Cost and gotchas
Android 8 or later. Irregular maintenance while the author finishes their thesis; 285 open issues.

## What it is not
Not a content provider: the app hosts nothing and the legality of the sources you add is your responsibility.

## Alternatives
No comparison in the README: Tachiyomi and Mihon are cited as the original projects.

## For you
Skip: reading for leisure, unrelated to data or AI.
