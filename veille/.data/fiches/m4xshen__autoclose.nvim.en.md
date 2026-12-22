# m4xshen/autoclose.nvim

> Minimalist **Neovim plugin** in Lua that automatically closes brackets and quotes.

## The problem
Typing closing characters by hand is repetitive.
Fuller plugins sometimes do too much.

## What it actually does
It closes, deletes and escapes pairs, and indents inside them.
It works in insert mode and, for most functions, on the command line.
Pairs and excluded file types are configurable.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> L["lua/autoclose.lua"]
  D["doc/autoclose.nvim.txt"] --> L
  S["stylua.toml"] --> L
  E[".editorconfig"] --> L
```

## Trying it
```lua
use 'm4xshen/autoclose.nvim'
require("autoclose").setup()
```

## Cost and gotchas
Free, MIT, Neovim 0.7 or later.
Disabled by default for the `text` type.

## What it is not
No treesitter analysis or "fast wrap".
It is not a complete replacement for nvim-autopairs.

## Alternatives
- nvim-autopairs: more features.
- ultimate-autopair.nvim: more features, including pair checking.

## For you
Skip it unless you code in Neovim: editor comfort, nothing at stake for data.
