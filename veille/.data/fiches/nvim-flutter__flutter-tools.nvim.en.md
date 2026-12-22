# nvim-flutter/flutter-tools.nvim

> **Neovim plugin** to run, debug and hot reload Flutter and Dart applications.

## The problem
Developing Flutter in Neovim requires manually driving the process, the devices and the analysis server.

## What it actually does
It configures `dartls`, launches the app with hot reload and picks devices and emulators.
It adds a widget tree, guides, logs, DevTools and debugging via nvim-dap.
Per-project configurations (flavor, target, variables) are declared in `.nvim.lua`.

## How it is wired
```mermaid
flowchart TD
  ft["flutter-tools.lua"] --> cmd["commands.lua"]
  ft --> lsp["lsp/init.lua"]
  cmd --> job["runners/job_runner.lua"]
  cmd --> dev["devices.lua"]
  job --> dap["dap.lua"]
  job --> vm["vm_service.lua"]
  lsp --> out["outline.lua"]
```

## Trying it
No shell command: add `nvim-flutter/flutter-tools.nvim` with `plenary.nvim` via lazy.nvim or `vim.pack`, then `:FlutterRun`.

## Cost and gotchas
Free; Neovim 0.11 minimum and the Flutter SDK installed.
Do not also configure `dartls` with lspconfig, and Flutter's `master` channel may cause problems.

## What it is not
It provides neither autocompletion nor code actions: that remains Neovim's LSP configuration.

## Alternatives
- emacs-lsp/lsp-dart: the same thing for Emacs.
- coc-flutter: if you already use coc.

## For you
Skip: it only serves Flutter mobile development, outside the data and AI scope.
