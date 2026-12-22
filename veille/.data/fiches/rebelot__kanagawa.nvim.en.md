# rebelot/kanagawa.nvim

> **Neovim color theme** inspired by the Great Wave off Kanagawa, in three variants.

## The problem
Default themes color TreeSitter groups and popular plugins poorly, which is tiring over long sessions.

## What it actually does
Offers the `wave`, `dragon` and `lotus` variants, with support for TreeSitter and many plugins. Optionally compiles to Lua bytecode. Palette and theme colors can be overridden. Also exports the palette to terminals and editors, with a 4.5:1 contrast.

## How it is wired
```mermaid
flowchart TD
  CV["colors/kanagawa.vim"] --> IN["lua/kanagawa/init.lua"]
  IN --> TH["themes.lua"]
  CO["colors.lua"] --> TH
  LIB["lib/color.lua"] --> TH
  TH --> HI["highlights/init.lua"]
  HI --> PL["highlights/plugins.lua"]
```

## Trying it
```lua
use "rebelot/kanagawa.nvim"
```
```vim
colorscheme kanagawa
```

## Cost and gotchas
Free. Requires a recent Neovim and a truecolor terminal. With compilation enabled, rerun `:KanagawaCompile` after every configuration change.

## What it is not
It is not a functional plugin, only appearance. `laststatus` and `cmdheight` must be set before `setup`.

## Alternatives
None named as an alternative; tokyonight.nvim is only cited for a diagnostics style.

## For you
Pure visual comfort for a Neovim user: no technical stake for data or AI work.
