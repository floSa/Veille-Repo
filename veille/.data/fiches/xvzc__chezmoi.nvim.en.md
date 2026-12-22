# xvzc/chezmoi.nvim

> **A Neovim plugin that edits chezmoi-managed files and applies the changes.**

## The problem
After editing a managed dotfile, you have to remember to run `chezmoi apply`.
The external command handles several files at once poorly.

## What it actually does
Edits with Neovim's native functions and applies on save in watch mode.
Lists managed files through Telescope, mini.pick, snacks or fzf-lua.
Configurable exclusion patterns and notifications.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/chezmoi.lua"] --> INIT["lua/chezmoi/init.lua"]
  INIT --> CMD["commands/init.lua"]
  CMD --> ED["commands/__edit.lua"]
  CMD --> LS["commands/__list.lua"]
  ED --> AP["commands/__apply.lua"]
  LS --> PICK["pick.lua"]
```

## Trying it
```bash
nvim
# :ChezmoiEdit ~/.zshrc --watch
# :ChezmoiList --include=files
```

## Cost and gotchas
Free. You need at least Neovim 0.9, plenary.nvim and chezmoi.

## What it is not
It is not a replacement for chezmoi.
It is only for editing from Neovim.

## Alternatives
None cited in the README.

## For you
Skip unless you use both Neovim and chezmoi: configuration convenience, nothing work-related.
