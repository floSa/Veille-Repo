# rafamadriz/friendly-snippets

> **Snippet collection** in VS Code format, for Neovim and Vim users.

## The problem
A snippet engine ships empty: you have to write the templates for each language yourself.

## What it actually does
Provides JSON snippet files per language, maintained by the community.
Per-framework extensions (Rails, Django, Vue) are present but disabled by default.
Works with any engine reading VS Code snippets: LuaSnip, vim-vsnip, coc-snippets.

## How it is wired
```mermaid
flowchart TD
  PKG["package.json"] --> PY["snippets/python/python.json"]
  PKG --> JS["snippets/javascript"]
  PKG --> GL["snippets/global.json"]
  PKG --> FW["snippets/frameworks"]
  VAL["debug/validate-snippets.js"] --> PY
```

## Trying it
With lazy.nvim, line to put in the configuration:
```lua
{ "rafamadriz/friendly-snippets" }
```

## Cost and gotchas
Free. With LuaSnip, add `lazy_load()` and declare the dependency, otherwise the snippets may not be detected.

## What it is not
It is not a snippet engine: you need one alongside.
Excluding and extending by filetype is the engine's job.

## Alternatives
None named in the README as a replacement.

## For you
Keep an eye on it only if you code in Neovim, where it saves writing Python templates by hand.
