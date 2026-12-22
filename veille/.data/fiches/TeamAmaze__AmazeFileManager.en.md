# TeamAmaze/AmazeFileManager

> Free **Android file manager**, in Material Design, for advanced users.

## The problem
The file manager shipped with a phone is often limited: no tabs, no root access, no archives or encryption.

## What it actually does
Copies, moves, deletes, compresses and extracts, across several tabs. Manages installed applications, explores as root, encrypts with AES, reads databases, archives, APKs and text. Cloud services require a paid add-on module. No ads or in-app purchases.

## How it is wired
```mermaid
flowchart TD
  GRA["build.gradle"] --> APP["app/src"]
  LIBS["gradle/libs.versions.toml"] --> GRA
  APP --> FO["file_operations - Rust"]
  APP --> CC["commons_compress_7z"]
  APP --> PS["portscanner"]
  FAST["fastlane/metadata"] --> APP
  TX[".tx/config - traductions"] --> APP
```

## Trying it
No command documented in the README: the application is downloaded from the stores.

## Cost and gotchas
Free application, paid cloud plugin. On Android KitKat, writes to an external SD card may fail: risk of file loss. APKs signed by others break the plugins.

## What it is not
It is not a sync or backup tool. Preinstalled redistribution is allowed but under GPL v3.

## Alternatives
None named; Amaze File Utilities is a companion application from the same publisher.

## For you
A consumer application unrelated to data or AI, useful at best on your own phone.
