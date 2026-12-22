# barrettruth/diffs.nvim

> **Treesitter syntax highlighting of diffs in Neovim, for those who review code.**

## The problem
Neovim diffs lose the language highlighting.
Review becomes slower.

## What it actually does
Highlights diffs in fugitive, Neogit and the `diff` filetype, down to the word or character.
The `:Diff` command compares against any revision and offers a review of the repository.
Detects and resolves merge conflicts.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/diffs.lua"] --> INIT["init.lua"]
  INIT --> CMD["commands.lua"]
  CMD --> PAR["parser.lua"]
  PAR --> HL["highlight.lua"]
  HL --> REN["render.lua"]
  INIT --> ATT["runtime/attach.lua"]
  ATT --> HL
```

## Trying it
```bash
nvim
# :lua vim.pack.add({ 'https://github.com/barrettruth/diffs.nvim' })
# :Diff review
```

## Cost and gotchas
Free, Neovim 0.9 at least (`vim.pack` requires 0.12). May conflict with diffview.nvim, mini.diff or git-conflict.nvim.

## What it is not
It is not a Git client.
Each block is parsed in isolation, highlighting may be imperfect.

## Alternatives
None presented as an alternative in the README.

## For you
Watch if Neovim is your editor, for code review; otherwise not applicable.
