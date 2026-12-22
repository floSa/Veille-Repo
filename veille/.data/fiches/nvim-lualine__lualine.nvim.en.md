# nvim-lualine/lualine.nvim

> **Configurable status line for Neovim, written in Lua.**

## The problem
The default status line is poor, and older alternatives slow down startup.

## What it actually does
Displays sections made of modules (mode, git branch, diagnostics, file, LSP), with themes and extensions. It loads only the requested components and accepts Lua functions as components.

## How it is wired
```mermaid
flowchart TD
  main["lualine.lua"] --> conf["config.lua"]
  main --> comp["component.lua"]
  comp --> comps["components/"]
  main --> hl["highlight.lua"]
  hl --> themes["themes/"]
  main --> ext["extensions/"]
```

## Trying it
```lua
require('lualine').setup()
```

## Cost and gotchas
Neovim 0.7 at minimum. A patched font is needed for icons.

## What it is not
Not a colour theme or a Neovim distribution. The README's performance measurement dates from 2022.

## Alternatives
- lightline: compared in the README, similar startup time.
- airline: compared, noticeably slower startup.

## For you
Skip in your watch: a well-known editor plugin, install it only if you work in Neovim.
