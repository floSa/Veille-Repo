# jithin-sabu/purge-app

> **Cache cleaner for macOS**, sending everything to the Trash, useful to developers.

## The problem
Caches, `node_modules`, Python environments and local models fill the disk without you seeing it.

## What it actually does
Analyzes application and development tool caches, large files, duplicates and Ollama or LM Studio models. Labels each item, uninstalls applications with their leftovers, schedules cleanup. Deletion limited to an allowlist.

## How it is wired
```mermaid
flowchart TD
  UI["ContentView.swift"] --> S["PurgeStore.swift"]
  S --> C["CacheScanner.swift"]
  S --> D["DevScanner.swift"]
  S --> FD["FileDeleter.swift"]
  FD --> T["Corbeille"]
  I["IntentRouter.swift"] --> S
```

## Trying it
```bash
brew install --cask jithin-sabu/tap/purge
```

## Cost and gotchas
macOS 13 minimum and full disk access required. Space is only freed after emptying the Trash. A daily update check goes out over the network, can be disabled.

## What it is not
Not an antivirus nor an optimizer. Unrecognized folders are ignored: the total is not everything that could be reclaimed.

## Alternatives
No alternative named in the README.

## For you
Worth watching if you develop on Mac: managing local models and Python environments answers a real need for space.
