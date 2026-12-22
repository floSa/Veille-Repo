# yuzono/tachiyomi-extensions

> **Catalog** of manga source extensions for Komikku, Mihon and compatible apps.

## The problem
Reader apps do not include sources: you need per-site adapters.

## What it actually does
Each adapter handles browsing, search, details, chapters and pages of a site.
Shared code provides networking and site families.
Automatically merges Keiyoushi updates every six hours.

## How it is wired
```mermaid
flowchart TD
  APP["Application lectrice"] --> KS["KeiSource.kt"]
  KS --> AM["AllManga.kt"]
  KS --> LR["LANraragi.kt"]
  AM --> HTTP["OkHttp.kt"]
  LR --> HTTP
  AM --> SITE["Fournisseurs de contenu"]
```

## Trying it
No command: add the URL `https://github.com/yuzono/manga-repo/raw/repo/index.pb` in the application.

## Cost and gotchas
Free; the lawfulness of the content served depends on the targeted sites, which are not affiliated. Sources break when sites change.

## What it is not
Not a reader app or a content host.
The project is not affiliated with the compatible applications.

## Alternatives
- Keiyoushi: the upstream repository whose updates it pulls in.

## For you
Skip it: leisure reading, with a legal risk on content and no professional value.
