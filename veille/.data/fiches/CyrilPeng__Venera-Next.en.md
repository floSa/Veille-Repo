# CyrilPeng/Venera-Next

> Cross-platform Flutter **comic reader** with JavaScript-extensible sources, for readers.

## The problem
Following series, reading local files and syncing progress across devices with a single app.

## What it actually does
Reads image folders, CBZ, 7Z, PDF and illustrated EPUB; continuous scrolling across chapters, TV and e-ink modes.
User-supplied JavaScript extensions add online sources.
WebDAV syncs settings and progress, backs up files or reads a library on a NAS.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> RUN["lib/app_runtime"]
  RUN --> FND["lib/foundation"]
  RUN --> FEA["lib/features"]
  FEA --> NET["lib/network"]
  NET --> RH["packages/rhttp"]
  FEA --> NATV["packages/venera_native"]
  FEA --> WV["desktop_webview_window"]
```

## Trying it
```bash
winget install --id CyrilPeng.VeneraNext --exact
```
Otherwise, install the APK, ipa, DMG or Linux package from the latest stable release.

## Cost and gotchas
Free, GPL-3.0. No source provided: you configure them yourself, within a legal framework.
Linux requires glibc 2.35; the HarmonyOS version is in testing and unsigned.

## What it is not
Not a manga catalogue or a hosting service.
Text-based EPUB, encrypted PDF and MOBI are not supported.

## Alternatives
- Venera: the original project, if you do not want this branch's additions.

## For you
Skip it for data / AI: it is a reading app, unrelated to your work.
