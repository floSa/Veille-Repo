# NvChad/ui

> **Neovim plugin** that adds a statusline, tabs, a dashboard and themes to your configuration.

## The problem
Assembling your own statusline, tabline, dashboard and themes in Neovim means tuning several plugins together.

## What it actually does
Provides a statusline (four styles), tabufline with per-tab buffers, terminals, a keybinding cheatsheet, nvdash, LSP rename and signature, and colour code highlighting.
Base46 applies themes to these modules; `MasonInstallAll` installs the declared Mason tools.

## How it is wired
```mermaid
flowchart TD
  NI["lua/nvchad/init.lua"] --> NC["lua/nvconfig.lua"]
  NI --> B46["lua/nvchad/base46/init.lua"]
  NI --> STL["stl statusline"]
  NI --> TAB["tabufline"]
  NI --> DSH["nvdash"]
  B46 --> CMP["cmp et blink"]
```

## Trying it
No documented shell command: you declare `nvchad/ui`, `nvchad/base46` and `plenary.nvim` in your plugin file and create `lua/chadrc.lua`.

## Cost and gotchas
Free. You need Neovim, a `chadrc.lua` with the same structure as `nvconfig.lua` and the base46 cache loaded in `init.lua`.

## What it is not
Not a complete distribution on its own, nor a plugin manager.
GPL-3.0 licence to consider if you redistribute the code.

## Alternatives
- Telescope: the README suggests it for picking a theme instead of volt.

## For you
Skip: it is editor comfort, adding nothing to data or MLOps work, unless you already live in Neovim.
