# dundee/gdu

> **Fast disk space analyzer** in Go, in the terminal or in the browser.

## The problem
A full disk, and `du` takes a long time to tell which folder is filling it.

## What it actually does
Walks folders in parallel, especially on SSD, sorts, filters by age or type, and lets you delete. Exports to JSON, can store in SQLite or Badger, and offers a local web interface with a treemap.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> APP["app.go"]
  APP --> TUI["tui.go"]
  APP --> WEB["webui/server.go"]
  TUI --> AN["pkg/analyze"]
  WEB --> AN
  AN --> DB["sqlite ou badger"]
  TUI --> DEL["deleter.go"]
```

## Trying it
```bash
gdu -d
gdu -t 10 /
gdu --no-delete
gdu --web /some/dir
```

## Cost and gotchas
Free. Deletion with `d` is permanent: use `--no-delete` to be safe. The web interface in read mode is not authenticated, keep it on localhost.

## What it is not
It is not an automatic cleaner. The gain on mechanical disks remains small.

## Alternatives
- ncdu: classic and widely available.
- diskus: faster in the published measurements, but total only.
- dua: similar, written in Rust.

## For you
Adopt it: on a server saturated with datasets, checkpoints and Docker images, it quickly finds the culprit.
