# windwp/nvim-ts-autotag

> A Neovim **plugin** that closes and renames HTML tags using treesitter.

## The problem
Closing every tag by hand and renaming both halves of a pair is tedious and error-prone.

## What it actually does
Automatically closes an opening tag and renames the matching tag.
Covers HTML, JSX, TSX, Vue, Svelte, Markdown, XML and others.
The configuration can be overridden per file type, with aliases for unsupported languages.

## How it is wired
```mermaid
flowchart TD
  P["plugin/nvim-ts-autotag.lua"] --> M["lua/nvim-ts-autotag.lua"]
  M --> CI["config/init.lua"]
  CI --> CF["config/ft.lua"]
  M --> IN["internal.lua"]
  IN --> UT["utils.lua"]
  TS["tests/specs"] --> IN
```

## Trying it
No shell command documented. The README gives a `require('nvim-ts-autotag').setup({...})` call to put in the Lua configuration.

## Cost and gotchas
Free. Neovim 0.9.5 minimum and the treesitter parsers for the language installed.
The old configuration via `nvim-treesitter.configs` is deprecated and will disappear in 1.0.0.

## What it is not
Not a language server or a formatter.
If a parser changes its node names, the rules can break.

## Alternatives
None named in the README.

## For you
Skip on the data side: web editing comfort for Neovim, add it only if you write HTML or JSX there.
