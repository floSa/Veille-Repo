# garymjr/nvim-snippets

> **Neovim plugin** that uses VSCode-format snippets with the native `vim.snippet`.

## The problem
VSCode snippet collections cannot be read directly by Neovim's native engine.

## What it actually does
Loads JSON snippet files and has `vim.snippet` expand them.
Supports friendly-snippets and offers an nvim-cmp source.
Lets you extend or ignore filetypes and choose the search folders.

## How it is wired
```mermaid
flowchart TD
  A["lua/snippets/config/init.lua"] --> B["lua/snippets/init.lua"]
  B --> C["utils/init.lua"]
  D["fichiers JSON"] --> C
  C --> E["utils/builtin.lua"]
  B --> F["utils/cmp.lua"]
  C --> G["vim.snippet"]
  F --> G
```

## Trying it
```bash
# configuration lazy.nvim, en Lua et non en shell
"garymjr/nvim-snippets"
```

## Cost and gotchas
Free. Neovim 0.10 or newer required.
You have to define the Tab and Shift-Tab mappings yourself; last push in 2024.

## What it is not
It is not a completion engine: nvim-cmp is optional and separate.
The snippets themselves are not provided without friendly-snippets.

## Alternatives
None named in the README.

## For you
Skip for professional monitoring, because it is an editor comfort and the repository has not moved since 2024.
