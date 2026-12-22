# keiyoushi/extensions-source

> **Manga and comics sources** as extensions, for Mihon- or Tachiyomi-compatible readers.

## The problem
An empty reader cannot query manga sites, each structured differently.

## What it actually does
Kotlin code for integrations that fetch catalogue, entries, chapters and images from external providers, with reusable bases (Madara, MangaThemesia, GigaViewer).

## How it is wired
```mermaid
flowchart TD
  R["application de lecture"] --> S["KeiSource.kt"]
  M["Madara.kt"]
  D["DragonTea.kt"] --> M
  T["MangaThemesia.kt"] --> S
  A["AllManga.kt"] --> S
  S --> F["fournisseur de contenu"]
```

## Trying it
No documented command. Add the repository in the application with the address:
```bash
https://github.com/keiyoushi/extensions/raw/repo/index.pb
```

## Cost and gotchas
Volunteer work: fixes and new sources with no guaranteed timeframe. Sites change and break the extensions.

## What it is not
Not an application, nor a project affiliated with Mihon or the content providers. The legality of the sources is not guaranteed.

## Alternatives
No alternative named in the README.

## For you
Skip: leisure use; at most an example architecture of many scrapers sharing a base.
