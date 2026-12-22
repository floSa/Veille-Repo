# kosayoda/nvim-lightbulb

> **Neovim plugin** that shows a lightbulb when an LSP code action is available.

## The problem
Code actions (fixes, refactoring) sometimes exist without any visible diagnostic.
Without a signal, you don't think to request them and you miss them.

## What it actually does
It queries the LSP server at the cursor position, then signals the available code actions.
The indicator can go in the sign column, as virtual text, in a floating window, on the line number, the line or the status line.
You can filter by action kind, ignore LSP clients or file types, and display code lenses.

## How it is wired
```mermaid
flowchart TD
  CF["lua/nvim-lightbulb/config.lua"] --> IN["lua/nvim-lightbulb/init.lua"]
  DO["doc/nvim-lightbulb.txt"] --> CF
  IN --> LS["requête LSP codeAction"]
  LS --> SG["colonne de signes"]
  LS --> VT["texte virtuel"]
  LS --> FL["fenêtre flottante"]
```

## Trying it
No documented shell command. With lazy.nvim, add `{ 'kosayoda/nvim-lightbulb' }`, then:
```bash
# dans la configuration Neovim (Lua)
require("nvim-lightbulb").setup({
  autocmd = { enabled = true }
})
```

## Cost and gotchas
Neovim 0.11 or later, and an LSP server already configured.
The autocommand is disabled by default: without `autocmd.enabled`, nothing is displayed.

## What it is not
It is not a code action menu nor an LSP server.
It signals availability, it does not apply the action.

## Alternatives
None named in the README.

## For you
Worth watching only if you code in Neovim, as the gain is editing comfort with no link to data work.
