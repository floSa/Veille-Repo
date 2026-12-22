# ComicSparks/jasmine

> **Cross-platform comic reader** in Flutter, with restricted content.

## The problem
Reading and caching a service's comics on mobile and desktop with a single app.

## What it actually does
Categories, search, favorites, history, cache, comments and accounts, on Android, iOS, macOS, Windows and Linux. The README announces a service in Rust, absent from the files analyzed.

## How it is wired
```mermaid
flowchart TD
  main["main.dart"] --> init["init_screen.dart"]
  init --> app["app_screen.dart"]
  app --> reader["comic_reader_screen.dart"]
  app --> dl["comic_download_screen.dart"]
  reader --> meth["basic/methods.dart"]
  dl --> meth
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Restricted content: check local laws. Commercial use is forbidden by the README despite the MIT license.

## What it is not
Not a guaranteed source of rights-cleared content, nor a documented generic file reader.

## Alternatives
None named in the README.

## For you
Skip it: restricted content and no link to data or AI.
