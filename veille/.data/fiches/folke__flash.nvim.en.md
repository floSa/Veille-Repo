# folke/flash.nvim

> **Neovim plugin for label-based navigation** to jump quickly to any position in the code.

## The problem
Reaching a precise point on screen takes many keystrokes with the standard motions.

## What it actually does
Adds labels during `/` and `?` searches.
Enhances `f`, `t`, `F`, `T` and offers a standalone jump mode.
Selects Treesitter nodes.
Allows remote, multi-window and repeatable actions.

## How it is wired
```mermaid
flowchart TD
  INIT["init.lua"] --> CFG["config.lua"]
  INIT --> ST["state.lua"]
  ST --> SI["search/init.lua"]
  ST --> LAB["labeler.lua"]
  LAB --> JUMP["jump.lua"]
  TS["plugins/treesitter.lua"] --> ST
```

## Trying it
No shell command: declare the plugin with lazy.nvim.
```lua
{ "folke/flash.nvim", event = "VeryLazy", opts = {} }
```

## Cost and gotchas
Neovim 0.8 minimum compiled with LuaJIT.
Defining the keymaps with `:lua` breaks dot repeat.

## What it is not
Not a file search engine.
Search with labels is disabled by default.

## Alternatives
- leap.nvim: another jump plugin listed in the README.
- hop.nvim: word jumping.
- vim-sneak: jumping by pair of characters.

## For you
Watch it: a real gain only if you code in Neovim.
