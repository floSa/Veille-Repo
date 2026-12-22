# xzbdmw/colorful-menu.nvim

> **Neovim plugin that colors completion menus with treesitter.**

## The problem
Single-color completion entries blur together name, type and import.

## What it actually does
Recomposes each language server entry and applies treesitter highlighting to it.
Handles notably Python, Rust, Go, TypeScript and Lua, with a fallback by item kind.
Works with nvim-cmp, blink.cmp and native completion.

## How it is wired
```mermaid
flowchart TD
  RB["repro_blink.lua"] --> INIT["init.lua"]
  RC["repro_cmp.lua"] --> INIT
  RN["repro_native_completion.lua"] --> INIT
  INIT --> UTIL["utils.lua"]
```

## Trying it
With lazy.nvim:
```lua
return { "xzbdmw/colorful-menu.nvim" }
```

## Cost and gotchas
Free; you need the treesitter parsers for the languages and a completion engine.

## What it is not
Not a completion engine: display only.

## Alternatives
None named in the README.

## For you
Skip it unless you use Neovim daily: a purely visual improvement.
