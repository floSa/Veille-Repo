# folke/which-key.nvim

> **A Neovim plugin** that shows available keybindings as you type, for Neovim users.

## The problem
A Neovim configuration piles up dozens of keybindings that get forgotten.
Finding the right one means rereading your configuration.

## What it actually does
Opens a floating window listing the possible continuations after a key, based on the `desc` attributes.
Organizes mappings as a tree, with groups, icons and three layouts (`classic`, `modern`, `helix`).
Built-in plugins show marks, registers and spelling suggestions.
A "hydra" mode keeps the window open.

## How it is wired
```mermaid
flowchart TD
  init["lua/which-key/init.lua"] --> map["mappings.lua"]
  map --> tree["tree.lua"]
  init --> trig["triggers.lua"]
  trig --> state["state.lua"]
  state --> layout["layout.lua"]
  layout --> view["view.lua"]
  view --> win["win.lua"]
```

## Trying it
Install via lazy.nvim with the spec `"folke/which-key.nvim"`; if something goes wrong, `:checkhealth which-key`.
No shell command in the README.

## Cost and gotchas
Free; Neovim 0.9.4 or later. The mapping syntax changed in v3: old configurations need migrating.

## What it is not
It is not a keybinding manager outside Neovim.
It does not create the native keybindings it describes.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: useful if you code in Neovim, otherwise not relevant to your data work.
