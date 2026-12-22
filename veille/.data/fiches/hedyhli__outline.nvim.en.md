# hedyhli/outline.nvim

> Neovim sidebar that displays the code's symbol tree.

## The problem
In a long file, you lose the structure and look for functions by hand.

## What it actually does
It pulls symbols from LSP, CoC, Markdown, Norg or man pages, follows the cursor, folds the tree, previews and lets you rename or run code actions. It is a fixed continuation of symbols-outline.nvim.

## How it is wired
```mermaid
flowchart TD
  INIT["init.lua"] --> SIDE["sidebar.lua"]
  SIDE --> PROV["providers/init.lua"]
  PROV --> LSP["nvim-lsp.lua"]
  PROV --> MD["markdown.lua"]
  SIDE --> PARSE["parser.lua"]
  PARSE --> VIEW["view.lua"]
```

## Trying it
```lua
require("outline").setup({})
```

## Cost and gotchas
Free, MIT. Neovim 0.7 minimum (0.8 recommended) and a configured LSP client. The call to `setup()` is mandatory.

## What it is not
It is not a language server nor a file explorer.

## Alternatives
The README points to a list of alternatives without naming them in the excerpt read.

## For you
Ignore outside Neovim; in Neovim, useful to browse a large Python module.
