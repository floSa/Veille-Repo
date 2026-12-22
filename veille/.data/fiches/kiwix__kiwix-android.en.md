# kiwix/kiwix-android

> **Offline Android reader** for ZIM archives, to browse Wikipedia without a network.

## The problem
Without a connection, or with an expensive one, online encyclopaedias are inaccessible.

## What it actually does
Reads ZIM archives, a highly compressed open format, via Libkiwix. Downloads files, exports bookmarks. Two variants: Play Store, limited to the application's reserved folders, and full, which reads anywhere.

## How it is wired
```mermaid
flowchart TD
  SRC["buildSrc/"] --> CORE["core/src/"]
  CORE --> APP["app/src/"]
  APP --> STD["standalonemodule/"]
  APP --> PLAY["playstoremodule/"]
  APP --> BRD["branded/src/"]
  BEN["benchmark/"] --> APP
```

## Trying it
```bash
./gradlew build
```
After cloning and importing into Android Studio.

## Cost and gotchas
Free, Android 7.1 to 15. The Play Store variant deletes your ZIM files on uninstall if they are in its folders. Building requires a Java 21 JDK.

## What it is not
Not a web browser nor a tool for creating ZIM archives. The Play Store variant does not open a ZIM placed anywhere in storage.

## Alternatives
- kiwix-android-branded: repository of branded applications, for dedicated distribution.

## For you
Skip as a development tool: a consumer reader, useful only for consulting documentation offline.
