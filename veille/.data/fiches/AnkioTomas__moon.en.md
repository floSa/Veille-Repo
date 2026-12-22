# AnkioTomas/moon

> **KOReader plugin that adds a library, online sources and reading aids.**

## The problem
On an e-reader, books come from several sources and progress stays scattered across devices.

## What it actually does
Adds to KOReader a desktop with a single shelf (local, WebDAV, WeRead and online sources), quick panels, a dictionary, AI explanations and bilingual translation. Progress and notes are kept locally then synced. Documentation in Chinese.

## How it is wired
```mermaid
flowchart TD
  ME["_meta.lua"] --> DK["desktop/"]
  DK --> UI["ui/"]
  DK --> FT["features/"]
  FT --> SR["source/"]
  FT --> AI["ai.lua"]
  SR --> UT["utils/"]
  TS["tests/"] --> FT
```

## Trying it
```bash
./tests/run.sh
```
Installation without a command: copy `book.koplugin/` into KOReader's `plugins/`.

## Cost and gotchas
KOReader 2026.07 or later; a Kindle must be jailbroken first. Features are still changing: keep the `.moon/` folder before updating. The AI features depend on a service not detailed in the README.

## What it is not
Does not replace KOReader. The web library is another repository, AnkioTomas/book.

## Alternatives
None cited in the README.

## For you
Skip unless you read on an e-reader with Chinese sources: nothing to take from it on the data or AI side.
