# WhoIsSethDaniel/mason-tool-installer.nvim

> **Automatic installation** of the Neovim language servers and linters declared in a list.

## The problem
Mason installs tools by hand, one by one. Reproducing the same environment on another machine is tedious.

## What it actually does
The `ensure_installed` list is compared with the packages present, then Mason installs or updates. Pinnable versions, conditions, startup delay, debounce in hours, cleanup commands and user events.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/mason-tool-installer.lua"] --> INIT["lua/mason-tool-installer/init.lua"]
  CFG["ensure_installed"] --> INIT
  INIT --> MASON["Mason"]
  SE["selene.toml"] --> INIT
  NV["neovim.yml"] --> SE
```

## Trying it
```bash
cd <plugin dir>
git clone https://github.com/WhoIsSethDaniel/mason-tool-installer.nvim
```

## Cost and gotchas
Free, requires Mason. lspconfig, null-ls or nvim-dap names require the corresponding bridges.

## What it is not
It is not a package manager: all the work is done by Mason. `:MasonToolsClean` removes whatever is not in the list.

## Alternatives
None cited in the README.

## For you
Worth watching if you version a Neovim configuration shared between machines; otherwise Mason alone is enough.
