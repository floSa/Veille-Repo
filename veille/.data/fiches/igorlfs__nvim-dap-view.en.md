# igorlfs/nvim-dap-view

> Debugging interface for Neovim, plugged into nvim-dap.

## The problem
`nvim-dap` drives the debugger but leaves the display of variables, stack and breakpoints for you to build.

## What it actually does
It offers watch expressions, call stack, breakpoints, variable inspection and modification, REPL, virtual text values and hover. Sections are switched from the winbar.

## How it is wired
```mermaid
flowchart TD
  PLUG["plugin/dap-view.lua"] --> API["lua/dap-view.lua"]
  API --> ACT["actions.lua"]
  API --> AUTO["autocmds.lua"]
  COMP["complete.lua"] --> ACT
  ACT --> VIEWS["sections et vues"]
  AUTO --> VIEWS
```

## Trying it
```lua
vim.pack.add({
 { src = "https://github.com/igorlfs/nvim-dap-view", version = vim.version.range("1.*") },
})
```
Then `:DapViewOpen` during a debugging session.

## Cost and gotchas
Free, GPL-3.0. Neovim 0.11 minimum and `nvim-dap` configured with an adapter.

## What it is not
It is not a debugger: without `nvim-dap` and an adapter, it does nothing.

## Alternatives
None named in the README.

## For you
Worth trying if you debug Python in Neovim; in another editor, not applicable.
