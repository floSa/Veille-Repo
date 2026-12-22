# mistricky/codesnap.nvim

> **Neovim plugin** that turns a selected code snippet into a polished image.

## The problem
Sharing code as screenshots produces hard-to-read images and requires an external tool.

## What it actually does
Generates an image of the selection, copied or saved as PNG, SVG or HTML, with highlighting, breadcrumbs, line numbers and watermark. An ASCII mode exists. The Rust generator is downloaded precompiled.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/codesnap.lua"] --> IN["codesnap/init.lua"]
  IN --> CF["config.lua"]
  IN --> FE["fetch.lua"]
  FE --> SO["generator .so"]
  IN --> GL["generator/src/lib.rs"]
  GL --> SC["snapshot_config.rs"]
```

## Trying it
```bash
CodeSnap
CodeSnapSave /path/to/your/snapshot.png
CodeSnapASCII
```

## Cost and gotchas
Neovim 0.9 or later. On first launch, a binary is downloaded. Under Wayland, the clipboard may empty itself without `wl-clip-persist`.

## What it is not
Not a tool outside Neovim. The v2 configuration is incompatible with the v1 one.

## Alternatives
CodeSnap, the library and its command line, if you are not using Neovim.

## For you
Ignore unless you often publish code from Neovim: a convenience with no effect on the core work.
