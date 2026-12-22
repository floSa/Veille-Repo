# gbprod/nord.nvim

> **Neovim theme with the Nord palette, close to the official Vim and VS Code themes.**

## The problem
Existing ports drifted from the original and asked the author for too much tweaking.

## What it actually does
Colors syntax, Treesitter, LSP, the terminal and lualine with the Nord palette. `setup` allows transparency, styles, color overrides and a colorblind mode. Integrations cover bufferline, glance and toggleterm.

## How it is wired
```mermaid
flowchart TD
  CO["colors/nord.lua"] --> INIT["lua/nord/init.lua"]
  INIT --> CFG["config.lua"]
  CFG --> DEF["defaults.lua"]
  INIT --> PAL["colors.lua"]
  PAL --> SYN["syntax.lua"]
  PAL --> PLUG["lua/nord/plugins"]
```

## Trying it
No shell command documented: you declare `gbprod/nord.nvim` in lazy, then in Neovim `colorscheme nord`.

## Cost and gotchas
Neovim 0.8 or newer. The configuration must come before loading the theme.

## What it is not
It is not an official theme of the Nord project. Colorblindness simulation is not implemented.

## Alternatives
- shaunsingh/nord.nvim: another port, considered further from the original.
- folke/tokyonight.nvim: another palette, a source of inspiration for the code.

## For you
Skip, unless you use Neovim and like Nord, because it is an aesthetic choice with no effect on your work.
