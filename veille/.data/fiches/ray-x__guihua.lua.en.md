# ray-x/guihua.lua

> **Lua library of floating windows and lists for Neovim plugin authors.**

## The problem
Otherwise each Neovim plugin has to recode lists, previews and fuzzy search.
The default `vim.ui.select` and `vim.ui.input` remain basic.

## What it actually does
Provides floating windows, list and text views, previews and a diff view.
Replaces `vim.ui.input` and `vim.ui.select`.
Sorts by fuzzy search with fzy, in pure Lua or via FFI after compilation.
Offers a tabbed catalog.

## How it is wired
```mermaid
flowchart TD
  A["init.lua"] --> B["gui.lua"]
  B --> D["listview.lua"]
  B --> E["textview.lua"]
  D --> F["view.lua"]
  F --> G["floating.lua"]
  D --> K["listviewctrl.lua"]
  K --> L["lua/fzy/init.lua"]
  L --> M["match.c"]
```

## Trying it
```bash
python3 scripts/git_commit_agent.py --dry-run
```
This is a tool of the repository itself. Installation is done through lazy.nvim or Packer with `build = 'cd lua/fzy && make'`.

## Cost and gotchas
Free (MIT). The FFI version requires `make` and a C compiler.
Usage documentation is limited to the test files.

## What it is not
Not a plugin useful on its own: it is mainly a dependency of other plugins (Navigator.lua is cited).
It is not a complete file search engine.

## Alternatives
- No alternative named in the README.

## For you
Skip: useful only if you write a Neovim plugin or use a plugin that depends on it.
