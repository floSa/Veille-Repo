# EdenEast/nightfox.nvim

> Configurable colour theme for Vim and Neovim, with seven variants.

## The problem
Having consistent colours across editor, plugins and terminals.

## What it actually does
Seven palettes, colour and group overrides, colour-blind mode.
The configuration is compiled to a cache to speed up startup.
Exports colours to alacritty, kitty, tmux, wezterm and others.

## How it is wired
```mermaid
flowchart TD
  CO["colors/nightfox.vim"] --> IN["init.lua"]
  IN --> CF["config.lua"]
  IN --> PA["palette"]
  PA --> SP["spec.lua"]
  SP --> GR["group"]
  GR --> CM["compiler.lua"]
  PA --> EX["extra"]
```

## Trying it
```vim
Plug 'EdenEast/nightfox.nvim'
colorscheme nightfox
```

## Cost and gotchas
Free, MIT. Neovim 0.8 or Vim 9 with Lua, true color terminal required.

## What it is not
Not an editor configuration.
Not usable with the default macOS Terminal.

## Alternatives
No alternative named in the README.

## For you
Skip it: an aesthetic choice, with no effect on your work.
