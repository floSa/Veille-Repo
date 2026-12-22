# ej-shafran/compile-mode.nvim

> **Neovim plugin** reproducing Emacs's compilation mode, for rerunning commands.

## The problem
Rerunning a command and jumping to errors from the terminal interrupts editing.

## What it actually does
Runs a command in a dedicated buffer and reruns it at will.
Parses errors with regular expressions and lets you jump to them.
Follows directory changes, filters or renders ANSI sequences, with Telescope and Lualine extensions.

## How it is wired
```mermaid
flowchart TD
  PC["plugin/command.lua"] --> IN["compile-mode/init.lua"]
  IN --> CI["config/internal.lua"]
  IN --> ER["errors/init.lua"]
  IN --> DR["dir.lua"]
  IN --> AN["ansi.lua"]
  IN --> TE["extensions/telescope.lua"]
  SP["spec/"] --> IN
```

## Trying it
```bash
# configuration Lazy (Lua) :
# { "ej-shafran/compile-mode.nvim", version = "^5.0.0",
#   dependencies = { "nvim-lua/plenary.nvim" } }
# puis, dans Neovim : :Compile
```

## Cost and gotchas
Neovim 0.10 minimum and plenary.nvim. Default command `make -k`, to adapt per file type.

## What it is not
Not a build system or a linter.
Advanced ANSI color requires baleia.nvim.

## Alternatives
None named in the README.

## For you
Worth watching: useful if you run tests and Python scripts from Neovim, otherwise irrelevant.
