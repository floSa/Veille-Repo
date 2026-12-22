# b0o/incline.nvim

> Neovim plugin of small floating statuslines, one per window.

## The problem
With a global statusline, you no longer know which file is in which window, and the native winbar takes up a line.

## What it actually does
A Lua render function describes the content of each bar: name, icon, diagnostics, Git diffs. You set position, margins and hiding conditions based on cursor, focus or buffer type.

## How it is wired
```mermaid
flowchart TD
  INIT["init.lua"] --> CFG["config/init.lua"]
  CFG --> VAL["validate.lua"]
  INIT --> MAN["manager.lua"]
  MAN --> WL["winline.lua"]
  MAN --> DEB["debounce.lua"]
  WL --> HL["highlight.lua"]
```

## Trying it
```lua
require('incline').setup()
```

## Cost and gotchas
Free, MIT. Neovim required; the advanced examples need nvim-web-devicons, nvim-navic or gitsigns.

## What it is not
It is not a ready-to-use global statusline: you code the style yourself.

## Alternatives
None named in the README; Neovim's built-in winbar is the native solution.

## For you
Skip unless you code in Neovim with several windows: visual comfort only.
