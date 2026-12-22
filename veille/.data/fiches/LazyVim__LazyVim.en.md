# LazyVim/LazyVim

> Ready-to-use and modifiable **Neovim configuration**, for developers working in the terminal.

## The problem
Building a Neovim configuration from scratch takes hours.
Frozen distributions are hard to adapt.

## What it actually does
Loads default options, keymaps and autocommands, then the plugins via lazy.nvim.
Brings editing, LSP, Treesitter, formatting, linting and interface.
Extras add AI, languages, debugging and testing.
User files load afterwards and can override everything.

## How it is wired
```mermaid
flowchart TD
  I["init.lua"] --> C["config/init.lua"]
  C --> O["options.lua"]
  C --> S["plugins/init.lua"]
  S --> L["lazy.nvim"]
  L --> E["editor.lua"]
  L --> X["extras"]
```

## Trying it
```bash
git clone https://github.com/LazyVim/starter ~/.config/nvim
rm -rf ~/.config/nvim/.git
nvim
```

## Cost and gotchas
Neovim 0.11.2 or later with LuaJIT, Git 2.19 and a C compiler.
Back up your old configuration before cloning.

## What it is not
Not a separate editor: a layer on top of Neovim.
Learning the keymaps is still up to you.

## Alternatives
No alternative named in the README.

## For you
Skip unless you want to work in Neovim: it is an editor matter, not a data practice.
