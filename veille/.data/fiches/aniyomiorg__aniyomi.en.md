# aniyomiorg/aniyomi

> **Android app for reading manga and watching anime, derived from Mihon.**

## The problem
Following and viewing manga and anime from several sources requires separate apps.

## What it actually does
Reads and plays local content or content from extension sources.
Organises a library into categories, with scheduled updates and backups.
Syncs progress with MyAnimeList, AniList, Kitsu and others; video player based on mpv-android.

## How it is wired
```mermaid
flowchart TD
  user(("Utilisateur")) --> browse["Browse and search"]
  browse --> sources["Sources and extensions"]
  user --> lib["Library"]
  user --> reader["Reader"]
  user --> player["Player"]
  user --> track["External tracking"]
```

## Trying it
No command documented in the README: the app is downloaded from the project.

## Cost and gotchas
Free under Apache-2.0, Android 8.0 minimum.
The repository is archived: no more fixes to expect.

## What it is not
Provides no content: the README states that the app hosts nothing and is not affiliated with any provider.

## Alternatives
No alternative named in the README.

## For you
Skip: an archived leisure app, nothing for a data or AI profile.
