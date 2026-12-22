# catppuccin/nvim

> **Color theme for Neovim in four variants, with integrations for many plugins.**

## The problem
Neovim plugins show mismatched colors when the theme does not cover them.

## What it actually does
Offers the Latte, Frappé, Macchiato and Mocha flavors, with color overrides.
Colors LSP, treesitter and automatically detected plugins.
Compiles the configuration into a cache to speed up startup.

## How it is wired
```mermaid
flowchart TD
  col["colors/catppuccin.lua"] --> init["init.lua"]
  init --> pal["palettes"]
  init --> map["mapper.lua"]
  map --> syn["syntax.lua"]
  map --> integ["integrations"]
  map --> comp["compiler.lua"]
  comp --> hl["highlighter.lua"]
```

## Trying it
```lua
vim.pack.add { { src = "https://github.com/catppuccin/nvim", name = "catppuccin" } }
vim.cmd.colorscheme "catppuccin-nvim"
```

## Cost and gotchas
Free under MIT. Neovim 0.8 minimum and a 24-bit color terminal.

## What it is not
Not a theme for classic Vim nor a complete Neovim configuration.

## Alternatives
No alternative named in the README.

## For you
A matter of taste: take it if you code in Neovim, no effect on your data work.
