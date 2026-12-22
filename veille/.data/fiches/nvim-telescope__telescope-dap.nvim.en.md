# nvim-telescope/telescope-dap.nvim

> **Telescope extension** displaying data from the nvim-dap debugger, for Neovim users.

## The problem
nvim-dap's built-in interface is rudimentary for browsing breakpoints, variables and call stacks.

## What it actually does
Provides Telescope pickers for commands, configurations, breakpoints, variables and frames.
Replaces `dap`'s internal UI: any command that uses it opens a Telescope prompt.
Frames from external code are highlighted with `NvimDapSubtleFrame`.
All the code lives in `dap.lua`.

## How it is wired
```mermaid
flowchart TD
  TL["telescope.nvim"] --> DAP["_extensions/dap.lua"]
  ND["nvim-dap"] --> DAP
  TS["nvim-treesitter (optionnel)"] --> DAP
  DAP --> CM["commands et configurations"]
  DAP --> BP["list_breakpoints"]
  DAP --> VF["variables et frames"]
```

## Trying it
```bash
# dans la configuration Neovim (Lua), après telescope.setup()
# require('telescope').load_extension('dap')
# puis, dans Neovim : :Telescope dap commands
```

## Cost and gotchas
Free. Requires nvim-dap and telescope.nvim.
The last push dates from 2024; the override of dap's interface is automatic once the extension is loaded.

## What it is not
Not a debugger: adapters still have to be configured in nvim-dap.
No full debugging interface with panels.

## Alternatives
None named in the README.

## For you
Watch: relevant only if you debug Python in Neovim; otherwise it does not touch your workflow.
