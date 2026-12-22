# mikesmithgh/kitty-scrollback.nvim

> **Neovim plugin** that opens the Kitty terminal's scrollback to search, copy and rerun.

## The problem
Finding and reusing old output in a terminal is awkward with the mouse.

## What it actually does
A shortcut opens the scrollback in Neovim. You select, copy, paste or execute in Kitty, possibly after editing in a floating window. The current command line can also be edited under bash, fish or zsh.

## How it is wired
```mermaid
flowchart TD
  PK["kitty_scrollback_nvim.py"] --> LA["launch.lua"]
  LA --> KC["kitty_commands.lua"]
  LA --> IN["init.lua"]
  IN --> CF["configs"]
  IN --> WI["windows.lua"]
  IN --> KM["keymaps.lua"]
```

## Trying it
```bash
sh -c "$(curl -s https://raw.githubusercontent.com/mikesmithgh/kitty-scrollback.nvim/main/scripts/mini.sh)"
nvim --headless +'KittyScrollbackGenerateKittens'
nvim +'KittyScrollbackCheckHealth'
```

## Cost and gotchas
Neovim 0.10 and Kitty 0.43 minimum. You have to enable Kitty's remote control, to be limited with `socket-only`. Read the script before running it from the web.

## What it is not
Useless outside Kitty. tmux support was removed in version 9.

## Alternatives
An Alternatives section exists in the README but is not reproduced here.

## For you
Worth watching, or adopting if you already work with Kitty and Neovim, for rereading long training logs.
