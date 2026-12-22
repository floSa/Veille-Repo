# neanias/everforest-nvim

> **Everforest colour theme** rewritten in Lua for Neovim, with light and dark variants.

## The problem
The original Everforest theme is not written in Lua for modern Neovim configurations.

## What it actually does
Applies three background hardness levels in light or dark, with Treesitter, LSP, terminal and lualine support.
Colours and highlight groups can be overridden.

## How it is wired
```mermaid
flowchart TD
  CS["colors/everforest.lua"] --> IN["init.lua"]
  IN --> CO["colours.lua"]
  IN --> HI["highlights.lua"]
  HI --> CU["colour_utility.lua"]
  IN -.-> LL["lualine/themes/everforest.lua"]
```

## Trying it
No shell command: add it with `vim.pack` or lazy.nvim, then `colorscheme everforest`.

## Cost and gotchas
Free. Overriding a group replaces the default style: repeat the colours you want to keep.

## What it is not
Not a complete port of the original's options.

## Alternatives
- everforest: the original theme, with more options.

## For you
Skip it: a matter of editor taste, adds nothing to your work.
