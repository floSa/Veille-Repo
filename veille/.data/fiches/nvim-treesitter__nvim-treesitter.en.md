# nvim-treesitter/nvim-treesitter

> **Installs tree-sitter parsers** in Neovim and provides highlighting and folding queries.

## The problem
Regular-expression highlighting remains approximate.
Installing parsers by hand is tedious.

## What it actually does
Installs, updates and removes parsers; provides queries for highlighting, folding, injections and indentation.
The highlighting itself comes from Neovim.
Lets you add custom parsers.

## How it is wired
```mermaid
flowchart TD
  CMD["plugin/nvim-treesitter.lua"] --> CONF["config.lua"]
  CMD --> ASY["async.lua"]
  FT["plugin/filetypes.lua"] --> QUE["runtime/queries/"]
  CONF --> QUE
  TST["tests/"] --> QUE
```

## Trying it
```lua
require('nvim-treesitter').install { 'rust', 'javascript', 'zig' }
```

## Cost and gotchas
Neovim 0.12.0 or later, `tar`, `curl`, `tree-sitter-cli` 0.26.1 and a C compiler. Incompatible rewrite: the old configuration has to be redone.

## What it is not
Not compatible with lazy loading.
Indentation remains experimental.

## Alternatives
The `master` branch of the same repository: frozen, for Nvim 0.11.

## For you
Watch: useful if Neovim is your editor, otherwise not applicable.
