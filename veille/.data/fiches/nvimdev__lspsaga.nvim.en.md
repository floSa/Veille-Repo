# nvimdev/lspsaga.nvim

> Neovim plugin that dresses up LSP features in floating windows.

## The problem
Neovim's native LSP interface is minimal.

## What it actually does
Based on the code: actions, reference search, hover, rename, diagnostics and symbol outline in dedicated windows.

## How it is wired
```mermaid
flowchart TD
  P["plugin/lspsaga.lua"] --> I["init.lua"]
  I --> C["command.lua"]
  C --> A["codeaction/init.lua"]
  C --> F["finder/init.lua"]
  A --> W["window.lua"]
```

## Trying it
No command documented: the README points to the website.

## Cost and gotchas
Free; assumes Neovim and language servers already configured.

## What it is not
It is not a language server. The README documents neither usage nor prerequisites.

## Alternatives
None named in the README.

## For you
Skip: editor comfort, and the README does not allow judging without reading the website.
