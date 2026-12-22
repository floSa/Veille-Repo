# folke/neoconf.nvim

> **Neovim extension** managing global and per-project settings in JSON, for developers.

## The problem
Setting up language servers per project forces you to modify your global Lua configuration.

## What it actually does
Merges global settings and a local `.neoconf.json`, with hot reload of LSP servers.
Imports settings from VS Code, coc.nvim and nlsp-settings.
Settings autocompletion through schemas.

## How it is wired
```mermaid
flowchart TD
  IN["init.lua"] --> WS["workspace.lua"]
  WS --> SE["settings.lua"]
  SE --> IM["import.lua"]
  SE --> JS["jsonc.lua"]
  IN --> PL["plugins/lspconfig.lua"]
  SC["schema.lua"] --> SJ["schemas/"]
```

## Trying it
```lua
{ "folke/neoconf.nvim" }
require("neoconf").setup({})
```

## Cost and gotchas
Free, Neovim 0.7.2 minimum. `setup` must come before `nvim-lspconfig`.

## What it is not
Not a language server manager nor a complete Neovim configuration.
The API section mixes the names Neodev and Neoconf.

## Alternatives
- nlsp-settings.nvim: a source of settings that neoconf can import.

## For you
Watch it if you work in Neovim on several Python projects: per-repository LSP settings avoid tinkering with your configuration.
