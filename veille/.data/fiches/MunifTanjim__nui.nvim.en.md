# MunifTanjim/nui.nvim

> Lua **library** of UI components, for Neovim plugin authors.

## The problem
Creating floating windows, menus or inputs with Neovim's raw API is verbose.
Every plugin rewrites the same plumbing.

## What it actually does
Offers content blocks (text, line, table, tree) and components (popup, input, menu, split, layout).
The components are extended through inheritance thanks to a small included object library.
Tests accompany each module.

## How it is wired
```mermaid
flowchart TD
  OB["nui/object"] --> PP["nui/popup"]
  OB --> TX["nui/text"]
  TX --> LN["nui/line"]
  PP --> IP["nui/input"]
  PP --> MN["nui/menu"]
  PP --> LY["nui/layout"]
  SP["nui/split"] --> LY
```

## Trying it
No shell command. The README gives the line for `vim-plug`:
```bash
Plug 'MunifTanjim/nui.nvim'
```

## Cost and gotchas
Free. Requires Neovim 0.5.0 at minimum.
The line above goes in the Neovim configuration, not in a terminal.

## What it is not
Not a plugin usable as is: it is used to build them.
No visible feature without Lua code.

## Alternatives
None named in the README.

## For you
Skip it unless you are writing a Neovim plugin: it is a UI development building block, not a data tool.
