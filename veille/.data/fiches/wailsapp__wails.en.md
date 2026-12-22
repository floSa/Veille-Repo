# wailsapp/wails

> **Desktop framework** combining a Go backend and a web interface in a single binary.

## The problem
Giving a Go program an interface otherwise means a web server opened in a browser.

## What it actually does
Packs Go code and frontend into a binary that uses the system's rendering engine.
Go calls from JavaScript with generated TypeScript types.
Native menus and dialogs, a CLI for creating and building.

## How it is wired
```mermaid
flowchart TD
  C["v2/cmd"] --> P2["v2/pkg"]
  P2 --> I2["v2/internal"]
  E["v3/examples"] --> P3["v3/pkg"]
  P3 --> I3["v3/internal"]
  W["website/docs"] --> P2
  M["docs/mpress"] --> P3
```

## Trying it
```bash
go install github.com/wailsapp/wails/v2/cmd/wails@latest
go install github.com/wailsapp/wails/v3/cmd/wails3@latest
```

## Cost and gotchas
Free. Go is required. v3 is in beta; v2 is the stable version.

## What it is not
Not a full Electron: no embedded browser, so rendering depends on the system's.

## Alternatives
Electron: mentioned by the README, without a repository link.

## For you
Skip: relevant to Go developers, not to data work in Python.
