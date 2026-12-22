# Kuingsmile/PicList

> Desktop application for uploading images and managing cloud storage, derived from PicGo.

## The problem
Hosting the images of a Markdown document means sending them by hand and then copying the links back.

## What it actually does
It uploads, browses, renames and deletes files in several storage services. It watermarks, compresses and converts images, and runs scripts. It receives uploads from Typora or Obsidian through a local API.

## How it is wired
```mermaid
flowchart TD
  R["src/renderer"] --> P["src/preload"]
  P --> M["src/main"]
  S["src/shared"] --> M
  S --> R
  V["electron.vite.config.js"] --> M
  B["electron-builder.cjs"] --> W[".winget/manifests"]
```

## Trying it
```bash
winget install Kuingsmile.PicList
brew install piclist --cask
pnpm install --frozen-lockfile
pnpm dev
```

## Cost and gotchas
Free; the target storage may be billed. Cloud credentials are entrusted to the application.

## What it is not
It is not a host. The Docker version is another repository, PicList-Core.

## Alternatives
- PicGo: the original base, simpler for uploading alone.
- PicList-Core: for an upload server without an interface.

## For you
Skip: useful for illustrated writing, but with no role in managing model data.
