# Automattic/harper

> **Local, lightweight English grammar checker**, integrated into text and code editors.

## The problem
Online checkers send the text to their servers, and local solutions use a lot of memory.

## What it actually does
Analyzes a document in a few milliseconds, on the machine, with nothing sent over the network.
A Rust core serves a language server, a CLI and a WebAssembly module.
Integrates with VS Code, Neovim, Helix, Emacs, Zed and Obsidian.

## How it is wired
```mermaid
flowchart TD
  LS["harper-ls"] --> CORE["harper-core"]
  CLI["harper-cli"] --> CORE
  WASM["harper-wasm"] --> CORE
  CORE --> COM["harper-comments"]
  JS["packages/harper.js"] --> WASM
  VS["packages/vscode-plugin"] --> LS
```

## Trying it
No command documented in the README; it points to the per-editor documentation.

## Cost and gotchas
Free, Apache-2.0, no account. English only.

## What it is not
Not a checker for French.
Not an LLM rewriter: it flags mistakes.

## Alternatives
- LanguageTool: preferable with a lot of memory and the n-gram dataset, according to the README.
- Grammarly: online service, paid and with little respect for privacy according to the author.

## For you
Worth watching, since it is useful for proofreading English docstrings and READMEs without data leaks, but it does not cover your French texts.
