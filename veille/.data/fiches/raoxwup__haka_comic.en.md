# raoxwup/haka_comic

> **Unofficial Flutter client** for the HaKa comics service, on mobile and desktop.

## The problem
Readers want a single client across all their platforms.
The author also says he uses it to learn Flutter.

## What it actually does
It lets you browse categories, lists and detail pages, then read.
Rust code handles ZIP archives and image-to-PDF conversion, and native bridges handle folder picking and downloads on Android and iOS.

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> F["client Flutter"]
  F --> A["MainActivity.kt"]
  A --> P["FolderPickerPlugin.kt"]
  F --> I["HakaFolderPickerPlugin.swift"]
  R["frb_generated.rs"] --> Z["compress.rs"]
```

## Trying it
No build command is documented; packages are downloaded from the Releases.
```bash
sudo apt install ./xxx.deb
```

## Cost and gotchas
The iOS IPA is unsigned and macOS or Windows may block installation.
The content belongs to its authors; the README asks for it to be deleted within 24 hours.

## What it is not
It is not the official application and has no link with HaKa.
Commercial use is forbidden by the README, and the screenshots are outdated.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip: an unofficial reading client, dependent on a third-party service and unrelated to data or AI.
