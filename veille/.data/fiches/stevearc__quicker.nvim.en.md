# stevearc/quicker.nvim

> Neovim **extension** that makes the quickfix window readable and editable, for developers.

## The problem
The native quickfix window is austere and does not let you fix, in place, results spread across several files.

## What it actually does
Syntax highlighting of results and display of context lines around each one.
The buffer is editable: `:w` propagates the changes to the affected files.
An API lets you open, close, toggle, expand and collapse the list.

## How it is wired
```mermaid
flowchart TD
  I["lua/quicker/init.lua"] --> CF["lua/quicker/config.lua"]
  I --> D["display.lua"]
  D --> CT["context.lua"]
  D --> H["highlight.lua"]
  I --> E["editor.lua"]
  E --> FC["filecache.lua"]
  FC --> FS["fs.lua"]
```

## Trying it
```sh
git clone --depth=1 https://github.com/stevearc/quicker.nvim.git \
  "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/pack/quicker/start/quicker.nvim
```
Then `require("quicker").setup()` in the configuration.

## Cost and gotchas
Free, Neovim 0.10 or later. It takes over `quickfixtextfunc`: other quickfix extensions conflict.

## What it is not
Not a search engine: it displays and edits results produced elsewhere.
Without Neovim it has no use.

## Alternatives
- nvim-bqf: adds a floating preview and fzf, compatible.
- trouble.nvim: a separate interface for the same lists.
- replacer.nvim: another editable quickfix, incompatible with this one.

## For you
Watch if you code in Neovim, since multi-file editing from the quickfix saves time on renames; otherwise irrelevant.
