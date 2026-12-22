# folke/trouble.nvim

> **Neovim extension** that gathers diagnostics, references and quickfix lists in one window.

## The problem
LSP errors and references are scattered across hard-to-read native lists.

## What it actually does
Displays diagnostics, definitions, references, symbols and incoming or outgoing calls.
Also receives results from Telescope and fzf-lua.
Tree views with configurable filters, sorts and formats, several windows at once.
Status line component.

## How it is wired
```mermaid
flowchart TD
  CMD["command.lua"] --> API["api.lua"]
  API --> SRC["sources/lsp.lua"]
  SRC --> ITEM["item.lua"]
  ITEM --> FILT["filter.lua"]
  FILT --> TREE["tree.lua"]
  TREE --> VIEW["view/init.lua"]
  VIEW --> REN["view/render.lua"]
```

## Trying it
```bash
Trouble diagnostics toggle
Trouble symbols toggle pinned=true win.relative=win win.position=right
```
Neovim commands; install with a manager such as lazy.nvim.

## Cost and gotchas
Free (Apache-2.0). Neovim 0.9.2 minimum, configured LSP client, font with icons recommended.

## What it is not
It is neither an LSP server nor a linter: it displays what they produce.
The current version is a rewrite; old configurations need to be revisited.

## Alternatives
None named in the README.

## For you
Keep an eye on it if you code in Neovim, since it makes Python diagnostics readable; otherwise not relevant.
