# rmagatti/auto-session

> Neovim **plugin** that automatically saves and restores sessions per folder.

## The problem
Closing Neovim loses open files and window layout.

## What it actually does
Saves on exit and restores on startup the session of the current folder, optionally per git branch. Filters folders, offers a picker (Telescope, Snacks, Fzf-Lua) and hooks.

## How it is wired
```mermaid
flowchart TD
  A["autocmds.lua"] --> I["init.lua"]
  C["config.lua"] --> I
  I --> L["lib.lua"]
  G["git.lua"] --> L
  I --> P["pickers/init.lua"]
  P --> T["telescope.lua"]
```

## Trying it
No shell command documented; declare `rmagatti/auto-session` in Lazy.nvim then, inside Neovim:
```bash
:AutoSession save
:AutoSession search
```

## Cost and gotchas
Free. A configuration error can make restoring fail and then disables saving.

## What it is not
Neither a project manager nor a multiplexer. By default, restores nothing if Neovim is launched with a file argument.

## Alternatives
Not documented.

## For you
Worth watching if you code in Neovim: a small, useful convenience for juggling repositories and branches.
