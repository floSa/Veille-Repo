# stevearc/aerial.nvim

> Neovim plugin showing the code outline to browse and jump between symbols.

## The problem
Finding your way around a long file without an overview of its functions and classes is tedious.

## What it actually does
Extracts symbols via treesitter, LSP or markdown and shows them in a side or floating window.
Integrates with Telescope, fzf, fzf-lua, Snacks and Lualine.
Disabled on very large files (10,000 lines or 2 MB).

## How it is wired
```mermaid
flowchart TD
  BI["backends/init.lua"] --> TS["treesitter"]
  BI --> LSP["lsp"]
  TS --> Q["queries/*.scm"]
  BI --> D["data.lua"]
  D --> T["tree.lua"]
  T --> R["render.lua"]
  R --> W["window.lua"]
```

## Trying it
```bash
git clone --depth=1 https://github.com/stevearc/aerial.nvim.git \
  "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/pack/aerial/start/aerial.nvim
```

## Cost and gotchas
Neovim 0.11 or later, with treesitter parsers or LSP. Call `aerial.setup()`.

## What it is not
Not a file explorer or a code analyser.

## Alternatives
None named in the README.

## For you
Watch if you code in Neovim; otherwise irrelevant.
