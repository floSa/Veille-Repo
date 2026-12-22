# navarasu/onedark.nvim

> **Neovim colour theme** inspired by Atom One Dark and One Light, in Lua.

## The problem
Older themes ignore Treesitter captures and LSP semantic tokens, hence poor highlighting.

## What it actually does
Offers dark and light variants, highlights adapted to several plugins and a style toggle by keybinding. Colours, code styles and groups can be overridden. A script exports the palette to kitty, alacritty, tmux and wezterm.

## How it is wired
```mermaid
flowchart TD
  A["colors/onedark.lua"] --> B["init.lua"]
  B --> C["colors.lua"]
  C --> D["palette.lua"]
  B --> E["highlights.lua"]
  B --> F["terminal.lua"]
  G["scripts/extras.lua"] --> H["extras kitty, tmux"]
```

## Trying it
No shell command. In your Neovim configuration, add the `navarasu/onedark.nvim` repository with your plugin manager, then:
```bash
require('onedark').setup { style = 'darker' }
require('onedark').load()
```

## Cost and gotchas
Neovim 0.9 or later; for 0.5 to 0.8, pin version `v0.1.0`. In Vimscript, booleans are written `v:true` and `v:false`.

## What it is not
Not a theme for classic Vim, and not a full editor configuration. It only changes colours.

## Alternatives
- joshdick/onedark.vim: for Vim or a Neovim older than 0.5.

## For you
Skip it: a purely aesthetic choice, with no effect on data work.
