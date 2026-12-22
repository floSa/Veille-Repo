# folke/noice.nvim

> **Neovim extension** that replaces the interface for messages, the command line and the completion menu.

## The problem
Neovim messages disappear or block the screen with the "more" prompt, and the command line remains rudimentary.

## What it actually does
Routes messages by filters to configurable views: popup, split, notification, virtual text. Offers a command line with syntax highlighting, a history via `:Noice`, status line components and history search with telescope or fzf-lua.

## How it is wired
```mermaid
flowchart TD
  init["lua/noice/init.lua"] --> ui["lua/noice/ui/"]
  init --> lsp["lua/noice/lsp/"]
  ui --> mgr["message/manager.lua"]
  lsp --> mgr
  mgr --> router["message/router.lua"]
  router --> view["lua/noice/view/"]
  view --> back["view/backend/"]
```

## Trying it
```bash
:checkhealth noice
```
Installation through a plugin manager (lazy.nvim or vim-plug), with `require("noice").setup()`.

## Cost and gotchas
Free. Requires Neovim 0.9 or later (nightly recommended) and nui.nvim; it relies on the experimental `vim.ui_attach` API.

## What it is not
Not stable by construction: the author calls it highly experimental and announces problems. Of no use outside Neovim.

## Alternatives
None named as a substitute in the README.

## For you
Ignore it for data and MLOps: it is editor comfort, to consider only if Neovim is your daily tool.
