# d4rken-org/sdmaid-se

> **Android cleaning and file management application for freeing up space.**

## The problem
Caches, leftovers from uninstalled applications and duplicates fill up a phone's storage.

## What it actually does
Spots orphaned data, deletes caches, applies filters, schedules actions, controls applications, analyses storage, deduplicates and compresses images. Root or ADB (Shizuku) access possible.

## How it is wired
```mermaid
flowchart TD
  dash["DashboardMainActionEngine.kt"] --> clean["AppCleaner.kt"]
  dash --> corpse["Corpse Finder"]
  dash --> dedup["Deduplicator"]
  ana["Analyzer.kt"] --> scan["StorageScanner.kt"]
  sched["Scheduler"] --> store["ScheduleStorage.kt"]
  clean --> root["RootManager.kt"]
```

## Trying it
No command documented: install through Google Play, GitHub or F-Droid.

## Cost and gotchas
GPL-3.0. The README announces an application that is still incomplete. It deletes data: review before confirming. Verify the APK according to SECURITY.md.

## What it is not
Neither an antivirus nor a booster. The internal detail of most tools is not established by the sources supplied.

## Alternatives
- SD Maid: the predecessor, rewritten by this project.

## For you
Skip: a personal Android utility, nothing to reuse for a data project.
