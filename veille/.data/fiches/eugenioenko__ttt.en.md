# eugenioenko/ttt

> Terminal code editor (TUI) as a single Go binary, for those who live in the terminal.

## The problem
Editing code on a server or over SSH without a graphical interface forces a choice between vim/nano and a heavy IDE.

## What it actually does
A TUI in Go: syntax highlighting, multi-cursors, explorer, search, command palette, Git integration, built-in terminal, LSP, DAP debugger, Lua or TypeScript plugins. Git and ripgrep are optional. No configuration required to start.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["ttt (binaire Go)"] --> B["LSP"]
  A --> C["DAP"]
  A --> D["Git"]
  A --> E["ripgrep"]
  A --> F["Plugins Lua/TS"]
```

## Trying it
```bash
curl -sSfL https://raw.githubusercontent.com/eugenioenko/ttt/main/install.sh | sh
ttt path/to/file
```

## Cost and gotchas
Free. `go install @latest` returns v1.14.0: the README asks to pin a hash. The built-in update can downgrade a build installed that way.

## What it is not
Not a proven replacement for VS Code: other editors are cited as targets, with no quantified comparison. Not a data or AI tool.

## Alternatives
VS Code, Zed and Sublime are cited by the README as editors it measures itself against.

## For you
Watch: handy for editing on remote machines without an IDE, but nothing specific to data or MLOps, and a single maintainer.
