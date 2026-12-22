# L3MON4D3/LuaSnip

> **Snippet engine for Neovim**, written in Lua, for developers who want dynamic templates.

## The problem
Static snippets handle neither choices, nor transformations, nor computed content.

## What it actually does
Handles tabstops, choices, nested and dynamic snippets, and regular expression triggers.
Loads collections in VSCode, SnipMate or Lua format.
Infers the file type at the cursor through Treesitter.
Works with autocompletion via `nvim-cmp` and `cmp_luasnip`.

## How it is wired
```mermaid
flowchart TD
  PV["plugin/luasnip.lua"] --> CF["lua/luasnip/config.lua"]
  CF --> DC["default_config.lua"]
  CF --> TY["_types.lua"]
  EX["Examples/snippets.lua"] --> CF
  TM["tests/test_master.sh"] --> TI["tests/integration"]
```

## Trying it
```bash
make install_jsregexp
```
Installation through a plugin manager (lazy, Packer, vim-plug).

## Cost and gotchas
Neovim 0.9 minimum. `jsregexp` requires `make` and a C compiler, especially on Windows.

## What it is not
Does not provide the snippets themselves: you need a collection such as friendly-snippets.
The full features require writing Lua.

## Alternatives
- vsnip.vim: project that inspired LuaSnip, cited in the README.

## For you
Worth watching: useful only if you code in Neovim and often repeat Python or YAML templates.
