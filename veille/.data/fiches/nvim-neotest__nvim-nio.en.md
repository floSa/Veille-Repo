# nvim-neotest/nvim-nio

> **Lua library** for asynchronous I/O for Neovim plugin authors.

## The problem
Writing asynchronous calls in Neovim with callbacks complicates logic and error handling.

## What it actually does
It offers coroutine-based tasks, inspired by asyncio, with events, files, processes, `vim.loop` functions, user input and a typed LSP client. Lua's standard `pcall` works for errors.

## How it is wired
```mermaid
flowchart TD
  init["init.lua"] --> tasks["tasks.lua"]
  init --> control["control.lua"]
  proc["process.lua"] --> uv["uv.lua"]
  file["file.lua"] --> uv
  gen["generate_lsp_types.lua"] --> types["lsp-types.lua"]
  init --> lsp["lsp.lua"]
```

## Trying it
```lua
{ "nvim-neotest/nvim-nio" }
```

## Cost and gotchas
Free, under MIT, with no configuration option. Asynchronous functions must be called from a task.

## What it is not
It is not a plugin usable on its own by a user: it is a plugin development dependency.

## Alternatives
None presented as an alternative; the README credits plenary.nvim and async.nvim as inspirations.

## For you
Skip unless you write a Neovim plugin; in Python, asyncio already covers this need.
