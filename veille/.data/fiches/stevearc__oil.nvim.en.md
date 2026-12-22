# stevearc/oil.nvim

> **A Neovim file explorer** that you edit like a text buffer.

## The problem
Renaming, moving or deleting several files in a classic explorer is laborious.

## What it actually does
Displays a directory as a buffer; changes are applied on save (`:w`).
Operates across directories and across adapters: local, SSH, S3.
Preview, trash, LSP operations; experimental Git support.

## How it is wired
```mermaid
flowchart TD
  setup["init.lua"] --> view["view.lua"]
  view --> mut["mutator/init.lua"]
  mut --> conf["confirmation.lua"]
  mut --> files["adapters/files.lua"]
  mut --> ssh["adapters/ssh.lua"]
  mut --> s3["adapters/s3.lua"]
```

## Trying it
Add `require("oil").setup()` to `init.lua`, then:
```bash
nvim .
nvim oil-s3://[bucket]/[path]
```

## Cost and gotchas
Neovim 0.10 or later. Trash is disabled by default: a saved deletion is permanent. S3 requires a configured `aws`.

## What it is not
It is not a tree view.
The SSH adapter does not support Windows servers.

## Alternatives
- mini.files: same principle with a column view.
- vim-vinegar: the ancestor, simpler.
- neo-tree: if you want a tree.

## For you
Watch: handy for manipulating remote and S3 files if you work in Neovim.
