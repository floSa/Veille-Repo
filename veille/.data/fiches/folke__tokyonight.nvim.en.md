# folke/tokyonight.nvim

> **Light and dark theme for Neovim, with variants for terminals and other tools.**

## The problem
Harmonising the colours of the editor, its plugins and the terminal by hand is tedious.

## What it actually does
Offers four styles (storm, moon, night, day), colours many Neovim plugins and provides files for Kitty, Alacritty, Tmux, Fish, Yazi and others. Colours and highlights can be redefined through Lua functions.

## How it is wired
```mermaid
flowchart TD
  cfg["config.lua"] --> colors["colors/init.lua"]
  colors --> groups["groups/*.lua"]
  util["util.lua"] --> groups
  extra["extra/init.lua"] --> out["extras/"]
  colors --> extra
```

## Trying it
```vim
colorscheme tokyonight
colorscheme tokyonight-night
```

## Cost and gotchas
Neovim 0.8.0 at minimum. Configuration must come before the call to `colorscheme`.

## What it is not
Not a functional plugin: only colours. The theme comes from a VS Code theme that it ports.

## Alternatives
- enkia/tokyo-night-vscode-theme: the original version for VS Code.

## For you
A matter of taste, with no technical stakes: ignore it in your watch, install it if you live in Neovim.
