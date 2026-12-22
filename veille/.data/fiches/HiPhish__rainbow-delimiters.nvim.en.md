# HiPhish/rainbow-delimiters.nvim

> **A Neovim plugin** that colors nested delimiters in alternation using Tree-sitter.

## The problem
In deeply nested code, spotting which parenthesis closes which block is tedious.

## What it actually does
Applies language-specific Tree-sitter queries, with a global or local strategy. The configuration can be overridden globally or per file type. It is a fork of nvim-ts-rainbow2.

## How it is wired
```mermaid
flowchart TD
  PL["rainbow-delimiters.lua"] --> SE["setup.lua"]
  SE --> CF["config.lua"]
  CF --> LB["lib.lua"]
  CF --> SG["strategy/global.lua"]
  CF --> SL["strategy/local.lua"]
  LB --> MT["match-tree.lua"]
  MT --> QU["queries/*.scm"]
```

## Trying it
Install it like any Neovim plugin. To run the tests:
```bash
ln -s .submodules .gitmodules
git submodule init
```

## Cost and gotchas
One Tree-sitter parser per language is required. Compatibility follows recent Neovim versions.

## What it is not
Not a full syntax highlighter nor a parenthesis checker.

## Alternatives
No competing one cited; nvim-ts-rainbow2 is the replaced ancestor.

## For you
Worth watching if you code in Neovim, for reading comfort on nested structures.
