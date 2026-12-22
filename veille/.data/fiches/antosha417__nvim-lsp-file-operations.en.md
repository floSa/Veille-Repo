# antosha417/nvim-lsp-file-operations

> **Neovim plugin** that notifies LSP servers of file creations, renames and deletions.

## The problem
Renaming a file in Neovim's explorer leaves imports pointing to the old name. You have to fix them by hand.

## What it actually does
It listens to events from neo-tree, nvim-tree or triptych and sends `workspace.fileOperations` requests to the LSP servers. The `:LFO` command and a Lua API trigger the same operations.

## How it is wired
```mermaid
flowchart TD
  cmd["plugin/lsp-file-operations.lua"] --> init["init.lua"]
  init --> conf["config.lua"]
  init --> util["util.lua"]
  init --> log["log.lua"]
  test["scripts/test-all.sh"] --> spec["spec/"]
  spec --> init
```

## Trying it
```bash
# commande tapée dans Neovim
:LFO rename <PATH/TO/NEW_FILE>
```

## Cost and gotchas
Load order matters: the explorer must be loaded before this plugin. Some servers also expect the extended client capabilities.

## What it is not
It is not a file explorer, and the effect depends on what each LSP server can do.

## Alternatives
Crysthamus/nvim-file-operations: project credited as the basis for part of the implementation.

## For you
Skip unless you code Python in Neovim, where it avoids breaking imports on rename.
