# SchneeHertz/exhentai-manga-manager

> Desktop **manager** for sorting and reading manga downloaded from ExHentai, adult content.

## The problem
A large local collection without tags is impossible to browse.

## What it actually does
Indexes a folder (folders, zip, rar, 7z), extracts the covers, fetches the tags from ExHentai, allows search, tag analysis and built-in reading.

## How it is wired
```mermaid
flowchart TD
  I["index.js"] --> FL["fileLoader/index.js"]
  I --> DB["modules/database.js"]
  FL --> Z["zip.js et archive.js"]
  I --> P["preload.js"]
  P --> V["App.vue"]
  V --> R["InternalViewer.vue"]
  R --> M["manga_reader en Rust"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Accessing ExHentai requires an account on that site; adults-only content and uncertain copyright.

## What it is not
Provides no manga. Of little interest outside this metadata source.

## Alternatives
not documented

## For you
Skip: an adult-content hobby, with no professional use.
