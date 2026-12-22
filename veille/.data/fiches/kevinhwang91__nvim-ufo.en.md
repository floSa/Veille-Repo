# kevinhwang91/nvim-ufo

> **Neovim extension** for more accurate and readable code folding, for Neovim users.

## The problem
Native folding is hard to read and less accurate than that of IDEs.

## What it actually does
Asks the LSP, treesitter or indentation as fallback for the foldable regions.
Keeps the highlighting of folded lines without blocking the editor.
Floating preview of a fold and customisable fold text.

## How it is wired
```mermaid
flowchart TD
  ufo["lua/ufo.lua"] --> fold["fold/manager.lua"]
  fold --> prov["provider/init.lua"]
  prov --> lsp["provider/lsp"]
  prov --> ts["treesitter.lua"]
  fold --> model["model/foldbuffer.lua"]
  model --> dec["decorator.lua"]
```

## Trying it
```bash
# Lua, avec Packer.nvim :
# use {'kevinhwang91/nvim-ufo', requires = 'kevinhwang91/promise-async'}
# puis require('ufo').setup()
```

## Cost and gotchas
Neovim 0.7.2 or later and `promise-async`. You need a high `foldlevel` and to remap `zR` and `zM`.
With the native LSP, declare the foldingRange capability yourself.

## What it is not
Not an LSP server nor a parser.
Nothing for VS Code or classic Vim.

## Alternatives
No alternative named in the README.

## For you
Watch it if you code in Neovim: a real comfort on large Python files; otherwise irrelevant.
