# MagicDuck/grug-far.nvim

> **Neovim extension** for project-wide search and replace, for developers.

## The problem
Multi-file replacements on the command line are blind: you discover mistakes afterwards, and the `rg` options are easy to forget.

## What it actually does
Opens a buffer with fields that drive `ripgrep` or `ast-grep`, displays the results with a diff, then replaces or resynchronises the hand-edited lines. Handles history, the quickfix list, preview and a replacement computed by a Lua or Vimscript script.

## How it is wired
```mermaid
flowchart TD
  A["plugin/grug-far.lua"] --> B["lua/grug-far.lua"]
  B --> C["farBuffer.lua"]
  C --> D["inputs.lua"]
  D --> E["actions/search.lua"]
  E --> F["engine/ripgrep.lua"]
  E --> G["engine/astgrep.lua"]
  C --> H["render.lua"]
```

## Trying it
No shell command. Installation with lazy.nvim through the declaration `'MagicDuck/grug-far.nvim'` followed by `require('grug-far').setup({})`, then `:GrugFar` in Neovim and `:checkhealth grug-far` if something goes wrong.

## Cost and gotchas
Neovim 0.11 or later and `ripgrep` 14 or later. `ast-grep` and a Nerd Font are optional. Synchronisation is disabled in multiline and reserved for `ripgrep`.

## What it is not
Not a search engine: it dresses up `rg` and `ast-grep`. Not a semantic refactoring tool, and useless outside Neovim.

## Alternatives
nvim-spectre: the original plugin of the genre, cited as inspiration.

## For you
Worth watching: useful if you code in Neovim, otherwise irrelevant since the tool does not exist outside that editor.
