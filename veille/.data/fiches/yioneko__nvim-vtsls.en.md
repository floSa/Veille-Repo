# yioneko/nvim-vtsls

> **A Neovim plugin** adding commands to the vtsls TypeScript language server.

## The problem
The features specific to vtsls (file rename, go to source) are not exposed by default in Neovim.

## What it actually does
Adds `:VtsExec` and `:VtsRename`, with import path updates.
Offers import sorting and cleanup, global fix and TypeScript version selection.
Provides a default server configuration for nvim-lspconfig.

## How it is wired
```mermaid
flowchart TD
  A["plugin/init.lua"] --> B["lua/vtsls/init.lua"]
  B --> C["config.lua"]
  B --> D["commands.lua"]
  B --> E["lspconfig.lua"]
  B --> F["rename.lua"]
  D --> G["async.lua"]
  D --> H["move_to_file.lua"]
```

## Trying it
```bash
# dans Neovim, pas dans un shell
:VtsExec organize_imports
:VtsRename ancien.ts nouveau.ts
```

## Cost and gotchas
Free. It assumes vtsls and nvim-lspconfig are already in place.
No license declared, and more than a year without a push.

## What it is not
It is not required to use vtsls: the README says so.
Server bugs are to be reported upstream.

## Alternatives
- typescript-tools.nvim: cited among the inspirations.
- typescript.nvim: another cited inspiration.

## For you
Skip unless you write TypeScript in Neovim, because there is no benefit outside that case.
