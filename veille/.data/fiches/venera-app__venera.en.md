# venera-app/venera

> Flutter **comic reader** for local files and online sources.

## The problem
Reading is scattered between local files and sites with different interfaces.

## What it actually does
Reads local or remote comics, manages favourites, downloads and history.
Online sources are JavaScript scripts run by the application.
Depending on the source, you can log in, comment and rate.
A headless mode is documented separately.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> home["pages/home_page.dart"]
  home --> reader["pages/reader/reader.dart"]
  home --> cs["comic_source.dart"]
  cs --> js["foundation/js_engine.dart"]
  cs --> dio["network/app_dio.dart"]
  reader --> hist["foundation/history.dart"]
```

## Trying it
```bash
flutter build apk
```

## Cost and gotchas
Free, but you need to install Flutter and Rust to build.
The project has been abandoned by its author, with 142 open issues.

## What it is not
Not a content catalogue: you have to supply the sources.
Third-party source scripts are code executed inside the application: only load them if you trust them.

## Alternatives
None named in the README, which invites you to fork.

## For you
Skip: an archived leisure application, with no value for data or AI work.
