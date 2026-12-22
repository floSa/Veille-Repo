# mrjones2014/smart-splits.nvim

> **Neovim extension** that resizes, moves and swaps windows, including between multiplexer panes.

## The problem
Native resizing is thought of as wider or narrower, and navigation stops at the edge of Neovim.

## What it actually does
Resizing and moving by direction, buffer swapping, configurable behavior at the edge, ignore lists.
Version 3 delegates tmux, Zellij, Kitty, WezTerm and Ghostty to separate extensions according to `PROTOCOL.md`.

## How it is wired
```mermaid
flowchart TD
  P["plugin/smart-splits.lua"] --> I["init.lua"]
  I --> M["move.lua"]
  I --> R["resize.lua"]
  M --> W["win.lua"]
  R --> W
  M --> B["backend.lua"]
```

## Trying it
```lua
return {
  'smart-splits-nvim/smart-splits.nvim',
  version = '^3.0.0',
}
```

## Cost and gotchas
Neovim 0.11 minimum. v3 breaks v2: renamed config keys and backends to install separately.
No shortcut is defined by default.

## What it is not
It is not a multiplexer, and the core ships no backend.
Automatic detection has disappeared.

## Alternatives
Not documented: the README names no competitor.

## For you
Ignore unless you work in Neovim with a multiplexer, because it is editor comfort with no effect on your data work.
