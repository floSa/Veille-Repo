# neovim/nvim-lspconfig

> **Ready-made language server configurations for Neovim's built-in LSP client.**

## The problem
Each language server needs its own command, file types and root markers.

## What it actually does
Stores one configuration per server in `lsp/`, which `vim.lsp.config` finds and merges with yours. `vim.lsp.enable` activates a server. Scripts generate the documentation and the Lua type annotations.

## How it is wired
```mermaid
flowchart TD
  LSP["lsp/*.lua"] --> DG["scripts/docgen.lua"]
  DG --> DC["doc/configs.md"]
  LSP --> GA["scripts/gen_annotations.lua"]
  ENTRY["lua/lspconfig.lua"] --> LUA["lua/lspconfig déprécié"]
  PLG["plugin/lspconfig.lua"] --> ENTRY
```

## Trying it
```bash
git clone https://github.com/neovim/nvim-lspconfig ~/.config/nvim/pack/nvim/start/nvim-lspconfig
npm i -g pyright
nvim main.py
```

## Cost and gotchas
Requires Neovim 0.11.3 or later; servers are installed separately. The old `require('lspconfig')` is deprecated and will eventually error.

## What it is not
It is neither the LSP client, which is in Neovim, nor a server installer. LSP bugs are reported to Neovim core.

## Alternatives
None named in the README.

## For you
Essential only if you code in Neovim; in that case it saves you writing the configuration for pyright and others.
