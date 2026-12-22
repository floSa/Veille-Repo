# brenoprata10/nvim-highlight-colors

> Neovim plugin that displays the colors written in code.

## The problem
A hex or `rgb()` code does not say which color it stands for without an external tool.

## What it actually does
It live-colors hex, rgb, hsl, CSS variables, names, ANSI and Tailwind classes, as background, text or virtual symbol. It also relies on language server colors and integrates with nvim-cmp and blink.cmp.

## How it is wired
```mermaid
flowchart TD
  INIT["init.lua"] --> BUF["buffer_utils.lua"]
  BUF --> PAT["patterns.lua"]
  PAT --> CONV["converters.lua"]
  PAT --> CSS["named-colors/css.lua"]
  PAT --> TW["named-colors/tailwind.lua"]
```

## Trying it
```lua
vim.opt.termguicolors = true
require('nvim-highlight-colors').setup({})
```

## Cost and gotchas
Free, MIT. Requires `termguicolors`; Tailwind is disabled by default.

## What it is not
It is not a color picker: it displays, it does not modify.

## Alternatives
None named in the README.

## For you
Skip outside CSS work in Neovim.
