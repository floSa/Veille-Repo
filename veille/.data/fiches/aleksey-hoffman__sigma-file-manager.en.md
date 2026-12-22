# aleksey-hoffman/sigma-file-manager

> **Desktop file manager** with fast search, tabs and extensions.

## The problem
The system file manager handles typo-tolerant search, split views and local sharing poorly.

## What it actually does
Global search that corrects typos and word order.
Tabs, split view, tags, quick preview and zip archives.
Sharing over the local network with QR code and FTP; network locations in alpha.
Extensions from a built-in marketplace.

## How it is wired
```mermaid
flowchart TD
  MAIN["src main.ts"] --> MODS["src modules"]
  MODS --> COMP["src components"]
  MODS --> STO["src stores"]
  MODS --> RS["src-tauri src"]
  API["packages api"] --> MODS
  E2E["e2e-webdriver"] --> MAIN
```

## Trying it
```bash
winget install sfm
flatpak install ./Sigma-File-Manager-*-linux.flatpak
sudo snap install sigma-file-manager --edge
```

## Cost and gotchas
Free. Licence not identified by GitHub. No macOS binary; the unsigned Windows version may trigger the antivirus.

## What it is not
It is not a server or synchronisation tool.
The portable Linux version is experimental.

## Alternatives
None named in the README.

## For you
Skip: desktop comfort unrelated to a data or MLOps workflow.
