# mrcjkb/rustaceanvim

> Neovim plugin that adds the features specific to rust-analyzer, for Rust developers.

## The problem
The standard LSP client only offers the common features and ignores the rust-analyzer extensions.

## What it actually does
It configures rust-analyzer without any call to `setup`.
It runs executables, tests and debugging, expands macros and explains errors.
It displays the crate graph, HIR and MIR, and provides a neotest adapter.

## How it is wired
```mermaid
flowchart TD
  ft["ftplugin/rust.lua"] --> init["init.lua"]
  init --> cfg["config/internal.lua"]
  init --> lsp["lsp/init.lua"]
  lsp --> cmd["commands/"]
  cmd --> run["runnables.lua"]
  run --> dap["dap.lua"]
```

## Trying it
```bash
nvim -u minimal.lua
```
Installation in the editor: `:Rocks install rustaceanvim`.

## Cost and gotchas
Neovim 0.12 and rust-analyzer required; do not configure rust_analyzer in parallel via lspconfig.

## What it is not
Not a completion engine.
Useless to a beginner, according to the README.

## Alternatives
- vxpm/ferris.nvim: for configuring the LSP client yourself.
- nvim-lspconfig: enough for basic LSP features.

## For you
Ignore unless you write Rust in Neovim: it is an editor setting, not a data tool.
