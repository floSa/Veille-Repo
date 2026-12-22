# nvim-lua/kickstart.nvim

> **Starter configuration** for Neovim, in a single commented file, to copy and modify.

## The problem
Starting from a blank Neovim or an opaque distribution leaves you with no bearings for your own configuration.

## What it actually does
A documented `init.lua` installs its plugins via `vim.pack`.
Optional plugins cover debugging, linting, Git, file tree and indentation.
It targets only the latest stable and nightly versions of Neovim.
The README details dependencies per system.

## How it is wired
```mermaid
flowchart TD
  N["Neovim"] --> I["init.lua"]
  I --> P["vim.pack"]
  P --> D["debug.lua"]
  P --> G["gitsigns.lua"]
  I --> H["health.lua"]
  I --> C["lua/custom/plugins"]
```

## Trying it
```bash
git clone https://github.com/nvim-lua/kickstart.nvim.git "${XDG_CONFIG_HOME:-$HOME/.config}"/nvim
nvim
```

## Cost and gotchas
Free, MIT. You need git, make, unzip, gcc, ripgrep, fd and tree-sitter.
Back up any existing configuration before cloning.

## What it is not
Not a distribution maintained for you: you become responsible for your copy.
The README advises using it as a template or a fork.

## Alternatives
- kickstart-modular.nvim: same content split over several files.

## For you
A good starting point if you want to edit over SSH on training machines with Neovim; useless if VS Code suits you.
