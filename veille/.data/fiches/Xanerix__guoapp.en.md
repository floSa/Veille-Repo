# Xanerix/guoapp

> **Flutter video player** for Chinese short dramas, for phone, tablet, computer and television.

## The problem
Watching short series from third-party sites on several devices requires an application suited to each one.

## What it actually does
Browses, plays and downloads episodes from sources installed as modules (the Hongguo source is built in). Handles following, history, multiple users and backups. Sends anonymous statistics that can be turned off.

## How it is wired
```mermaid
flowchart TD
  UI["lib/ui"] --> LIB["lib"]
  LIB --> BR["native/bridge main.go"]
  BR --> CORE["native/core"]
  LIB --> MK["packages/media_kit_video"]
  MPV["native/linux_mpv darwin_mpv"] --> MK
  LIB --> WK["worker statistiques"]
```

## Trying it
Installed from packages in the Releases. On macOS, before the first launch:
```bash
xattr -dr com.apple.quarantine /Applications/小果影视.app
```

## Cost and gotchas
The iOS packages are unsigned and the macOS one is not notarised. Project in development: data may be lost on an update. Manually installed modules are not verified.

## What it is not
Not an authorised service: no link with the publishers of the source sites, and the author asks that the application not be distributed publicly. Interface in Chinese.

## Alternatives
The README mentions an adaptation of code from fish2018, without offering an alternative.

## For you
Skip it: a viewing application with uncertain rights, unrelated to data or AI work.
