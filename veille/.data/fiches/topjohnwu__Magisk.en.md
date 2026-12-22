# topjohnwu/Magisk

> **A suite to obtain root access and customize Android, from Android 7 onwards.**

## The problem
Android forbids root access and modification of system partitions.
Modifying these partitions directly is risky and hard to undo.

## What it actually does
MagiskSU grants root to authorized applications, according to rules kept in a database.
Modules modify read-only partitions.
MagiskBoot unpacks and rebuilds boot images, and Zygisk runs code inside application processes.

## How it is wired
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> DL["DownloadEngine.kt"]
  UI --> FLASH["FlashZip.kt"]
  FLASH --> BOOT["boot/lib.rs"]
  APPS["Applications"] --> SU["su/mod.rs"]
  SU --> DB["MagiskDB.kt"]
  DAEMON["daemon.rs"] --> SU
```

## Trying it
No command documented: the README refers to its installation instructions and the GitHub downloads, the only official source.

## Cost and gotchas
Free, but you must modify the device's boot image, with a risk of bricking and losing the warranty.
Only bug reports from debug builds are accepted.

## What it is not
It is not an ordinary store application: it changes the phone's security level.
Some banking or enterprise applications may refuse a rooted device.

## Alternatives
None named in the README.

## For you
Skip it: phone customization, unrelated to data or MLOps, with a security risk on a work device.
