# folke/lazy.nvim

> **Neovim plugin manager** with lazy loading, for people who configure their editor.

## The problem
Many plugins slow startup and their versions drift from one machine to another.

## What it actually does
Installs and updates plugins, loads on event, command, filetype or keymap.
A `lazy-lock.json` file pins versions; built-in interface and profiling.
Partial clones and cached compilation of Lua modules.

## How it is wired
```mermaid
flowchart TD
  C["config.lua"] --> S["plugin.lua"]
  S --> L["loader.lua"]
  S --> M["manage/init.lua"]
  M --> G["git.lua"]
  M --> K["lock.lua"]
  L --> H["handler/init.lua"]
  M --> V["view/init.lua"]
```

## Trying it
No command documented in the README: see the documentation site.

## Cost and gotchas
Free. Neovim 0.8 with LuaJIT, Git 2.19; luarocks for rockspecs, Nerd font optional.

## What it is not
Not a preconfigured Neovim distribution.
Useless outside Neovim.

## Alternatives
not documented

## For you
Watch it: adopt it if you edit in Neovim, for reproducible environments; otherwise irrelevant.
