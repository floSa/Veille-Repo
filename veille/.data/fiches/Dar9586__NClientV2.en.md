# Dar9586/NClientV2

> Unofficial Android **client** for the adult site NHentai.

## The problem
Browsing the site from a phone is impractical: no local favourites or locking.

## What it actually does
Browses and searches galleries by tags, with inclusion or exclusion.
Downloads, manages favourites and bookmarks, hides excluded tags and protects access with a PIN code.
Works from Android 4.0.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle"] --> BG["build.gradle"]
  BG --> AB["app/build.gradle"]
  AB --> SRC["app/src"]
  TAGS["data/tags.json"] --> SRC
  FL["fastlane/metadata"] --> SRC
```

## Trying it
No documented command. Install the APK from the published releases.

## Cost and gotchas
Free. Depends entirely on a third-party site, which may change and break the app.
No push since July 2024.

## What it is not
Not an official app.
Content for adults only.

## Alternatives
None named in the README.

## For you
Skip it: an adult content app, unmaintained and unrelated to your job.
