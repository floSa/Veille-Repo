# nvim-lua/popup.nvim

> **Implementation of Vim's popup API for Neovim plugin authors.**

## The problem
Plugins written for Vim's `popup_*` API have no direct equivalent in Neovim.

## What it actually does
Translates `popup_create` options into Neovim floating window options. Handles borders, position, title, timeout, padding and line wrapping. Several features are missing: filters, callbacks, mouse, hidden windows.

## How it is wired
```mermaid
flowchart TD
  TS["lua/tests/basic_popup_spec.lua"] --> IN["lua/popup/init.lua"]
  RD["README.md"] --> IN
  IN --> UT["utils.lua"]
  IN --> CP["_compat.lua"]
  IN --> NV["Fenêtres flottantes Neovim"]
```

## Trying it
```bash
# dans la configuration Vim (vim-plug), pas dans un shell
Plug 'nvim-lua/plenary.nvim'
Plug 'nvim-lua/popup.nvim'
```

## Cost and gotchas
Free. Depends on plenary.nvim. The README marks it as a work in progress.

## What it is not
It is not a complete API: `pos` is partial and does not work with borders. No activity since June 2024.

## Alternatives
None cited in the README.

## For you
Skip for new development: unfinished and inactive, only useful as a dependency of a plugin you already use.
