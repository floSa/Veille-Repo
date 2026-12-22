# LazyVim/starter

> Configuration **template** for getting started with the LazyVim distribution of Neovim.

## The problem
Starting from an empty Neovim configuration requires a lot of setup.

## What it actually does
Provides a skeleton: `init.lua` loads the manager that installs LazyVim.
Separate files hold options, keymaps, autocommands and personal extensions.

## How it is wired
```mermaid
flowchart TD
  A["init.lua"] --> D["lua/config/lazy.lua"]
  D --> E["options.lua"]
  D --> F["keymaps.lua"]
  D --> G["autocmds.lua"]
  D --> H["lua/plugins/example.lua"]
```

## Trying it
No documented command. The README points to the LazyVim documentation.

## Cost and gotchas
Free. Neovim is required.
Little activity since December 2024, which is common for a template.

## What it is not
Not the distribution itself, only its starting point.

## Alternatives
None named in the README.

## For you
Skip unless you move to Neovim: it is only an editor configuration skeleton.
