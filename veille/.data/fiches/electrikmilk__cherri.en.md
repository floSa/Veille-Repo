# electrikmilk/cherri

> Programming language that compiles to an executable Apple Shortcuts shortcut, for shortcut authors.

## The problem
Large Shortcuts projects are hard to write and maintain in the visual editor.

## What it actually does
You write a `.cherri` file: lexer (`token.go`), parser (`parser.go`), standard library and action definitions, then `shortcutgen.go` builds the shortcut, `output.go` writes it and `signing.go` signs it. Typing, functions, file inclusion, importing actions from a Mac. VS Code extension and macOS IDE.

## How it is wired
```mermaid
flowchart LR
  A["main.go"] --> B["token.go"]
  B --> C["parser.go"]
  D["actions/*.cherri"] --> G["action.go"]
  C --> G
  G --> H["shortcutgen.go"]
  H --> I["output.go"]
  I --> J["signing.go"]
```

## Trying it
```bash
brew tap electrikmilk/cherri
brew install electrikmilk/cherri/cherri
nix profile install github:electrikmilk/cherri
cherri file.cherri
```

## Cost and gotchas
Free, GPL-2.0. Signing through macOS; otherwise, HubSign (RoutineHub API key) or another signing server. A single maintainer.

## What it is not
Not a general automation tool: it only targets Apple Shortcuts, within the limits of that platform.

## Alternatives
The README cites ScPL, Buttermilk and Jelly as inspirations; Buttermilk is the only other macOS language it knows of.

## For you
Ignore: Apple ecosystem automation, unrelated to data / AI / MLOps work.
