# nvim-orgmode/orgmode

> Lua reimplementation of Emacs Org mode, for Neovim users.

## The problem
Org regulars lose agenda and capture when moving to Neovim. Plain text notes alone schedule nothing.

## What it actually does
It parses org files with treesitter and provides agenda, tag search, capture and archiving. It handles clocking, repeating dates and export via Emacs or pandoc. Notifications and the LSP server are experimental.

## How it is wired
```mermaid
flowchart TD
  P["ftplugin/org.lua"] --> I["orgmode/init.lua"]
  I --> F["files/init.lua"]
  F --> FL["files/file.lua"]
  FL --> Q["queries/org"]
  I --> A["agenda/init.lua"]
  I --> C["capture/init.lua"]
```

## Trying it
No shell command. Lua configuration from the README:
```lua
vim.pack.add({ 'https://github.com/nvim-orgmode/orgmode' })
require('orgmode').setup({
  org_agenda_files = '~/orgfiles/**/*',
  org_default_notes_file = '~/orgfiles/refile.org',
})
```

## Cost and gotchas
Free, but Neovim 0.12.0 minimum. Org shortcuts and syntax require learning.

## What it is not
It is not parity with Emacs: Emacs Org plugins will not be integrated. Without Neovim, it is useless.

## Alternatives
- dhruvasagar/vim-dotoo: the plugin that inspired the author.

## For you
Skip unless you already organise your notes in Org under Neovim: a personal tool, no effect on your job.
