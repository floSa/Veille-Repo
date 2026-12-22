# haukuen/venera

> **Personal fork** of a Flutter comic reader with JavaScript sources, with WebDAV sync.

## The problem
Recovering history and favorites from one device to another requires a synchronization you control.

## What it actually does
Loads JavaScript sources, reads and manages favorites, syncs history, favorites and settings over WebDAV on a SQLite database.

## How it is wired
```mermaid
flowchart TD
  MA["lib/main.dart"] --> IN["lib/init.dart"]
  IN --> JS["js_engine.dart"]
  JS --> CS["comic_source.dart"]
  MA --> PG["lib/pages"]
  AD["app/adapters"] --> EN["sync/engine.dart"]
  EN --> WD["webdav_transport.dart"]
```

## Trying it
```bash
scoop bucket add endless https://github.com/haukuen/endless
scoop install venera
brew tap haukuen/tap
brew install --cask venera
```

## Cost and gotchas
Free. Do not share the WebDAV folder with the original project: risk of corrupted data.

## What it is not
Not a stable project: personal use with possible radical changes.

## Alternatives
- The original Venera project, mentioned without a link.

## For you
Ignore: a personal-use fork of a leisure reader.
