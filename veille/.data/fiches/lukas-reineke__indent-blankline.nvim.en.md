# lukas-reineke/indent-blankline.nvim

> **Neovim extension** that displays indentation guides and the current code scope.

## The problem
In a deeply nested file, you quickly lose track of the level you are at.

## What it actually does
Displays guides as virtual text, without concealing characters.
Highlights variable scope thanks to treesitter.
Allows multiple colours, coloured backgrounds and integration with rainbow-delimiters.
Configured with `require("ibl").setup()`.

## How it is wired
```mermaid
flowchart TD
  INIT["ibl/init.lua"] --> CONF["ibl/config.lua"]
  INIT --> AUTO["autocmds.lua"]
  AUTO --> IND["indent.lua"]
  AUTO --> SCOPE["scope.lua"]
  IND --> VIRT["virt_text.lua"]
  SCOPE --> VIRT
  HL["highlights.lua"] --> VIRT
```

## Trying it
No documented shell command; with lazy.nvim, declare the plugin then `require("ibl").setup()`.

## Cost and gotchas
Free. Requires the latest stable version of Neovim. Scope requires treesitter, and underlining may need terminal tweaking.

## What it is not
It is not a code formatter. It does not work with classic Vim, and the "scope" is not the current indentation level.

## Alternatives
No alternative named in the README.

## For you
Install it only if you code in Neovim; it is editor comfort, unrelated to data.
