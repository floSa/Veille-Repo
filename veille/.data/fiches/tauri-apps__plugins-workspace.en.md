# tauri-apps/plugins-workspace

> **Official Tauri plugins**, for desktop and mobile application developers.

## The problem
Accessing files, notifications, SQL or updates from Tauri would require writing native code.

## What it actually does
Monorepo of plugins, each with a Rust part and a JavaScript API: fs, sql, http, updater, notification, store, shell, etc. A table specifies support by platform.

## How it is wired
```mermaid
flowchart TD
  C["Cargo.toml"] --> P["plugins/"]
  W["pnpm-workspace.yaml"] --> P
  T["shared/template"] --> P
  P --> E["examples/api"]
  E --> E2E["packages/api-e2e"]
  CI[".scripts/ci"] --> C
```

## Trying it
No command documented in the README.

## Cost and gotchas
Rust 1.90 minimum. Support varies by platform, with untested cells; 490 open issues.

## What it is not
It is not Tauri itself, and not all plugins work on mobile.

## Alternatives
not documented

## For you
Watch if you want to package a local AI tool as a desktop application: the sql, fs and updater plugins avoid native code.
