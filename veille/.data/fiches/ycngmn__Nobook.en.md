# ycngmn/Nobook

> Lightweight **Android app** showing Facebook without ads or suggestions, with media download.

## The problem
The Facebook app forces ads and suggested posts on you.
Saving a photo or video is not always straightforward.

## What it actually does
It displays Facebook in a web view and filters out sponsored and suggested content.
It lets you download media.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  BG["build.gradle.kts"] --> AB
  LV["gradle/libs.versions.toml"] --> AB
  AB --> SRC["app/src"]
  PG["app/proguard-rules.pro"] --> SRC
```

## Trying it
```bash
git clone https://github.com/ycngmn/Nobook.git
cd Nobook
```
Then open and run the project in Android Studio.

## Cost and gotchas
Free. You need Android Studio to build it. The repository is archived, so the filters will no longer follow Facebook's changes.

## What it is not
Not an official client or an API. Filtering in a web view remains fragile.

## Alternatives
None cited in the README.

## For you
Skip it, as the project is archived and unrelated to data or AI.
