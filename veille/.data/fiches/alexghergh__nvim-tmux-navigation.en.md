# alexghergh/nvim-tmux-navigation

> **Neovim plugin** for moving between splits and tmux panes with the same shortcuts.

## The problem
Neovim inside tmux imposes two sets of keys depending on whether you are switching split or pane. You get it wrong constantly.

## What it actually does
A Lua rewrite of Vim Tmux Navigator: `init.lua` attempts the move within Neovim, then sends `select-pane` to tmux at the edge of the window. An option blocks tmux navigation when the pane is zoomed.

## How it is wired
```mermaid
flowchart TD
  conf["tmux.conf"] --> init["init.lua"]
  init --> split["Split Neovim voisin"]
  init --> util["tmux_util.lua"]
  util --> pane["Pane tmux voisin"]
```

## Trying it
```vim
Plug 'alexghergh/nvim-tmux-navigation'
```

## Cost and gotchas
Neovim 0.7.0 and tmux 3.2a or later, with lines to add to `~/.tmux.conf`. Detection fails in Poetry shells.

## What it is not
It does not save files on pane change and does not work with tmate.

## Alternatives
christoomey/vim-tmux-navigator: prefer it for save-on-switch or tmate.

## For you
Skip for professional monitoring: editor comfort, and the incompatibility with Poetry shells gets in the way of Python use.
