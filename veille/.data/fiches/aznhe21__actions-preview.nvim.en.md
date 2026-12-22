# aznhe21/actions-preview.nvim

> **Neovim plugin that previews the diff of LSP code actions.**

## The problem
Applying a code action blindly forces you to undo if the result disappoints.

## What it actually does
Computes the diff of each action and displays it in Telescope, mini.pick, snacks or nui.
Highlighting can go through delta, diff-so-fancy or a command of your choice.

## How it is wired
```mermaid
flowchart TD
  INIT["init.lua"] --> CFG["config.lua"]
  INIT --> ACT["action.lua"]
  INIT --> BI["backend/init.lua"]
  ACT --> HL["highlight.lua"]
  BI --> TE["telescope.lua"]
  BI --> SN["snacks.lua"]
```

## Trying it
With packer.nvim:
```lua
use { "aznhe21/actions-preview.nvim" }
```

## Cost and gotchas
Free; Neovim 0.10 minimum and one of the supported pickers.
Some language servers allow no preview at all.

## What it is not
Not a language server: it adds no actions.

## Alternatives
None named in the README.

## For you
Skip unless you code in Neovim, in which case it is a convenience with no data stakes.
