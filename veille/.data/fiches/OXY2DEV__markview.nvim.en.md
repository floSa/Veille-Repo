# OXY2DEV/markview.nvim

> **Markdown, LaTeX, Typst and YAML preview in Neovim**, for those who write in the terminal.

## The problem
Reading raw Markdown or formulas in the editor is tiring, and a browser on the side breaks the flow.

## What it actually does
Renders headings, tables, blocks, formulas and HTML directly in the buffer.
Hybrid mode (edit and preview) and synchronised split view.
Relies on tree-sitter parsers.

## How it is wired
```mermaid
flowchart TD
  PL["plugin/markview.lua"] --> MV["lua/markview.lua"]
  MV --> AC["autocmds.lua"]
  AC --> PA["parser.lua"]
  PA --> RE["renderer.lua"]
  RE --> HL["highlights.lua"]
  MV --> SP["spec.lua"]
```

## Trying it
```vim
:TSInstall markdown markdown_inline html latex typst yaml
```
Then, in `init.lua`: `vim.pack.add({ "https://github.com/OXY2DEV/markview.nvim" })`.

## Cost and gotchas
Neovim 0.10.3 minimum, tree-sitter parsers, Unicode font. Do not lazy-load. A few known display bugs.

## What it is not
Not an export or a faithful LaTeX rendering: basic syntax approximated in Unicode. Useless outside Neovim.

## Alternatives
None named in the README.

## For you
Try it if you work in Neovim on notes with formulas; otherwise your editor already previews Markdown.
