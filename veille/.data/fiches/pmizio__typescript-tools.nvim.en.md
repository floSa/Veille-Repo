# pmizio/typescript-tools.nvim

> **TypeScript Neovim plugin** that talks directly to tsserver, for large projects.

## The problem
`typescript-language-server` can be very slow or crash on large projects.

## What it actually does
Runs tsserver with its own input-output loop, without a proxy.
Translates between LSP and the tsserver protocol.
Commands to organize imports, fix and rename files.

## How it is wired
```mermaid
flowchart TD
  A["init.lua"] --> E["request_router.lua"]
  A --> B["config.lua"]
  E --> F["request_queue.lua"]
  E --> H["protocol/text_document/"]
  F --> J["rpc.lua"]
  J --> K["process.lua"]
  K --> L["tsserver.lua"]
```

## Trying it
Install via lazy.nvim, then:
```lua
require("typescript-tools").setup {}
```

## Cost and gotchas
Neovim 0.11, plenary, TypeScript 4.0 and Node required. Remove the old server's configuration.

## What it is not
Declares itself in early beta.
Neither a formatter nor a linter.

## Alternatives
typescript-language-server: the classic LSP server that this plugin replaces.

## For you
Skip it: only useful to someone who writes TypeScript in Neovim.
