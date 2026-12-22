# RyanYuuki/AnymeX

> **Tracking client** for anime and manga on AniList, MyAnimeList and Simkl.

## The problem
Keeping your progress up to date across several tracking services is repetitive.

## What it actually does
Manages progress through the official APIs of the three services.
Accepts third-party extensions for which the developer disclaims responsibility.

## How it is wired
```mermaid
flowchart TD
  U(("Utilisateur")) --> APP["Client AnymeX"]
  APP --> AL["AniList API"]
  APP --> MAL["MyAnimeList API"]
  APP --> SK["Simkl API"]
  AND["MainActivity.kt"] --> APP
  WIN["main.cpp"] --> APP
```

## Trying it
No command documented: download a release from the repo's links.

## Cost and gotchas
Accounts on the tracked services. Using third-party extensions engages your legal responsibility.

## What it is not
It is neither a host nor a content provider.

## Alternatives
None mentioned in the README.

## For you
Skip, since it is a hobby unrelated to data.
