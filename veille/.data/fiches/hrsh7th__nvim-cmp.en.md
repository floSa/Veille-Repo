# hrsh7th/nvim-cmp

> **Completion engine** in Lua for Neovim, fed by external sources.

## The problem
Neovim's native completion is limited for combining LSP, buffer, paths and snippets.

## What it actually does
Queries separately installed sources, filters entries and displays them in a menu.
Supports LSP completion, key mappings and ghost text.
Everything is configured in Lua.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/cmp.lua"] --> IN["cmp/init.lua"]
  IN --> CR["cmp/core.lua"]
  CR --> SR["source.lua"]
  SR --> EN["entry.lua"]
  EN --> MT["matcher.lua"]
  CR --> VW["view.lua"]
```

## Trying it
```vim
Plug 'hrsh7th/cmp-nvim-lsp'
Plug 'hrsh7th/nvim-cmp'
```

## Cost and gotchas
Real need: Neovim and a mandatory snippet engine. Keep an eye on the breaking changes ticket.

## What it is not
Not an AI code assistant. Hobby project: no guaranteed support.

## Alternatives
None named in the README.

## For you
Ignore unless Neovim is your editor: it brings nothing to data work itself.
