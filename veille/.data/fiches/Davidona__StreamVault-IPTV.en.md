# Davidona/StreamVault-IPTV

> Media player for Android TV, for those who already have IPTV playlists or subscriptions.

## The problem
Generic IPTV apps are awkward to use with a remote and handle large playlists poorly.

## What it actually does
It reads M3U, Xtream Codes, Stalker and Jellyfin sources, plus Stremio-compatible modules. Live, films, series, programme guide, recording, multi-view, parental controls, backups and Trakt sync. APK plugins can extend it.

## How it is wired
```mermaid
flowchart TD
  NAV["AppNavHost.kt"] --> BROWSE["SearchScreen.kt"]
  SETUP["configuration des sources"] --> API["API des fournisseurs"]
  BROWSE --> ROUTE["routage de lecture"]
  ROUTE --> COORD["PlayerEngineCoordinator"]
  COORD --> PLAYER["Media3PlayerEngine"]
  BACKUP["BackupManager.kt"] --> DRIVE["Google Drive"]
```

## Trying it
```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Cost and gotchas
Free, but the content comes from your providers. Exported backups contain passwords in clear text. Building requires Android Studio and a JDK 17.

## What it is not
It is not a content provider. Use is limited to streams you are entitled to watch.

## Alternatives
None named in the README.

## For you
Skip it: a living-room app, of no benefit to data or AI work.
