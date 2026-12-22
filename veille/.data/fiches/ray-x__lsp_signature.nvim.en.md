# ray-x/lsp_signature.nvim

> Neovim plugin showing the function signature as you type.

## The problem
Some completion plugins do not show signature help.

## What it actually does
Queries the LSP server asynchronously and displays the signature in a floating window or virtual text.
Highlights the current parameter and lets you navigate between overloads.
Can feed the status line.

## How it is wired
```mermaid
flowchart TD
  INIT["init.lua"] --> HLP["helper.lua"]
  INIT --> CA["codeaction.lua"]
  SPEC["signature_spec.lua"] --> INIT
  MIN["minimal.vim"] --> INIT
  MK["Makefile"] --> SPEC
```

## Trying it
```bash
# Lazy.nvim
# { "ray-x/lsp_signature.nvim", event = "InsertEnter", opts = {} }
```

## Cost and gotchas
Neovim 0.10 or later and a configured LSP server. Emojis may display badly depending on the terminal.

## What it is not
Not a completion engine. No default key mappings.

## Alternatives
- completion-nvim: cited as inspiration.

## For you
Skip unless you code in Neovim: a simple editor convenience.
