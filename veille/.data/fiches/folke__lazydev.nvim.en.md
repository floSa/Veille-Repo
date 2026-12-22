# folke/lazydev.nvim

> **Neovim plugin** configuring LuaLS on demand for editing your Lua configuration.

## The problem
Loading all the plugin libraries into LuaLS slows completion.

## What it actually does
It adds to the workspace only the modules called by `require` or annotated in open files.
It also loads extensions from LLS-Addons.
It provides completion sources for nvim-cmp, blink.cmp and coq_nvim.

## How it is wired
```mermaid
flowchart TD
  CF["config.lua"] --> I["init.lua"]
  I --> B["buf.lua"]
  B --> W["workspace.lua"]
  P["pkg.lua"] --> W
  W --> L["lspconfig.lua"]
  W --> C["cmp.lua"]
```

## Trying it
Installation in Lua with lazy.nvim, no shell command:
```bash
# { "folke/lazydev.nvim", ft = "lua", opts = {} }
```

## Cost and gotchas
Free; Neovim 0.10 minimum. Disable neodev.nvim.

## What it is not
Not a language server. The types of a plugin not called by `require` are missing unless preloaded.

## Alternatives
- folke/neodev.nvim: predecessor, to be uninstalled.

## For you
Useful only if you configure Neovim in Lua; unrelated to data.
