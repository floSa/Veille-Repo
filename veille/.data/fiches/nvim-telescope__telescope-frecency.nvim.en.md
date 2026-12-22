# nvim-telescope/telescope-frecency.nvim

> **Telescope extension** that ranks files by frequency and recency of opening.

## The problem
A classic file search does not bring up first the ones you open all the time.

## What it actually does
Keeps a score database of edited files and sorts the picker accordingly. `:workspace_tag:` tags restrict results to a folder, including `CWD` and `LSP`. Version 2 uses exponential decay.

## How it is wired
```mermaid
flowchart TD
  EXT["_extensions/frecency.lua"] --> INIT["frecency/init.lua"]
  INIT --> PICK["picker.lua"]
  PICK --> FIND["finder.lua"]
  FIND --> DB["database.lua"]
  DB --> V2["v2/database.lua"]
  PICK --> SORT["sorter/default.lua"]
```

## Trying it
```bash
:Telescope frecency
:Telescope frecency workspace=CWD
bin/run-tests
```

## Cost and gotchas
Neovim 0.11.7 and telescope.nvim required. 2.0.0 migrates the database and changes the ranking; the old file is kept.

## What it is not
Not a search inside file contents. Files never opened are only well ranked with a workspace.

## Alternatives
None cited in the README.

## For you
Watch if your editor is Neovim: useful in large repositories, unrelated to data.
