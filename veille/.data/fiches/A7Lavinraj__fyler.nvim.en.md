# A7Lavinraj/fyler.nvim

> A tree-style Neovim **file manager**, editable like a buffer, inspired by oil.nvim.

## The problem
Renaming or moving files from a classic explorer requires dedicated shortcuts. Buffer-type tools often lose the tree view.

## What it actually does
The `:Fyler` command opens a finder that shows the folder tree; buffer edits are applied to the file system. Extensions add git status, change watching and the trash. It also opens from Lua, with a choice of root folder and window type.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/fyler.lua"] --> CM["lua/fyler/command.lua"]
  CM --> FI["finder.lua"]
  FI --> ST["state.lua"]
  FI --> UI["lib/ui.lua"]
  FI --> SF["schemes/file.lua"]
  SF --> FS["lib/fs.lua"]
  FI --> GI["extensions/git.lua"]
  FS --> TR["extensions/trash.lua"]
```

## Trying it
```bash
nvim -c "lua vim.pack.add({ 'https://github.com/FylerOrg/fyler.nvim' })"
```
Then `:Fyler` in the editor; the README documents the `vim.pack.add` line and the command.

## Cost and gotchas
Free, requires Neovim 0.11 or later. Edits really touch the disk: check before saving.

## What it is not
It is not a standalone explorer outside Neovim. The README documents neither the detailed configuration options nor the known limits.

## Alternatives
- oil.nvim: the original model, editing a folder as a buffer.
- Neo-tree: a classic side tree.
- Mini.files: a lightweight explorer from the mini suite.

## For you
Watch it if Neovim is your editor and you miss a tree view in oil.nvim; no direct contribution to ML.
