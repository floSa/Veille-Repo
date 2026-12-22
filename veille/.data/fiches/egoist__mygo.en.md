# egoist/mygo

> **Go framework for desktop and mobile applications, with a web or native UI.**

## The problem
Wrapping an application in a full browser is heavy on memory. Native UIs in Go often require cgo and complicate cross-compilation.

## What it actually does
Each window displays either a web page in the system webview, or a native UI drawn on the GPU in pure Go, without cgo. A typed TypeScript client is generated from the Go code. It produces installers, Linux packages and signed updates, and also targets iOS and Android.

## How it is wired
```mermaid
flowchart TD
  ex["examples"] --> app["app.go et bridge.go"]
  ui["ui"] --> app
  cmd["cmd/mygo CLI"] --> app
  pkg["packages/bridge et cli"] --> app
  ui --> gpu["internal/gpu"]
  app --> plat["internal/darwin linux windows"]
  gpu --> plat
```

## Trying it
```bash
bunx mygo-cli init my-app      # or: npx mygo-cli init my-app
cd my-app
bun run dev
```
Native UI only:
```bash
go run github.com/egoist/mygo/cmd/mygo@v1.0.0-beta.14 init -template native my-app
cd my-app
go tool mygo dev
```

## Cost and gotchas
Go 1.27.3 or newer, and Bun for the web frontend. The version cited is a beta, and the repository dates from September 2026.

## What it is not
Not an embedded browser: web rendering depends on each system's webview, which may differ. Not yet a stable release.

## Alternatives
No alternative named in the README (Sparkle is only cited as an update model).

## For you
Worth watching: useful to wrap an internal tool in a lightweight application, but the beta is too young to commit a project to it.
