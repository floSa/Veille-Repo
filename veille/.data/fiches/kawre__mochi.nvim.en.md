# kawre/mochi.nvim

> Neovim library for building reactive interfaces described like HTML/CSS, with a Rust layout engine.

## The problem
Building an interface in Neovim forces you to redraw buffers by hand and manage windows yourself.

## What it actually does
You describe elements (blocks, flex, grid) with CSS-like properties. A Rust engine computes the layout, paints, and sends only the differences back to Neovim. Signals, memos and effects update the affected parts. A skill for coding agents and an `llms.txt` are provided.

## How it is wired
```mermaid
flowchart LR
  A[API Lua] --> B[Signaux et effets]
  B --> C[Moteur Rust]
  C --> D[layout]
  D --> E[paint]
  E --> F[diff]
  F --> G[patches du buffer]
```

## Trying it
```bash
npx skills add kawre/mochi.nvim
npx skills add kawre/mochi.nvim --skill mochi -g -a claude-code -y
make test
make bench
```
In Neovim: `:Mochi playground`, `:Mochi inspect`, `:checkhealth mochi`.

## Cost and gotchas
Free. Requires Neovim 0.10+ and `curl` to download the engine, or Rust 1.85+ to build it (Rust is not in the prerequisites list). API likely to change before 1.0.

## What it is not
It is not a ready-to-use plugin: it is a foundation for writing your own interfaces. It is not stable before 1.0, and it has no relation to the real web despite the CSS vocabulary.

## Alternatives
No alternative named in the README.

## For you
Watch: interesting if you tinker with your editor and drive Neovim with agents, but with no direct link to data or MLOps, and the API remains unstable.
