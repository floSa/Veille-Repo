# fsnotify/fsnotify

> **Go library for file system notifications**, common to Linux, Windows, macOS and BSD.

## The problem
Each system has its own API for signaling that a file changes.
Without a common layer, you have to write one backend per platform or poll the disk in a loop.

## What it actually does
A single API in `fsnotify.go`: you create a Watcher, add paths, read the `Events` and `Errors` channels.
Depending on the OS, the compiled backend is inotify, kqueue, ReadDirectoryChangesW or FEN.
fanotify, FSEvents and polling are not supported.

## How it is wired
```mermaid
flowchart TD
  FS["fsnotify.go Watcher"] --> INO["backend_inotify.go"]
  FS --> KQ["backend_kqueue.go"]
  FS --> WIN["backend_windows.go"]
  FS --> FEN["backend_fen.go"]
  INO --> INT["internal/internal.go"]
  CMD["cmd/fsnotify/main.go"] --> FS
```

## Trying it
```bash
go run ./cmd/fsnotify
```

## Cost and gotchas
Go 1.23 minimum. No recursive watching: add each folder. On Linux, the `max_user_watches` and `max_user_instances` limits fill up quickly.
NFS, SMB, `/proc` and `/sys` emit nothing.

## What it is not
It is not a synchronization service nor a task scheduler.
Watching a single file breaks with atomic writes: watch the parent folder.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: useful only if you write in Go an agent that reacts to incoming files, otherwise nothing to get from it in Python.
