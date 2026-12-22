# ghostty-org/ghostty

> **A native terminal and an embeddable library, for macOS, Linux and developers.**

## The problem
Terminals often force a choice between speed, features and native interface.
Writing a terminal sequence parser yourself takes a long time.

## What it actually does
The application handles windows, tabs, splits and modern protocols such as Kitty images.
It rests on a core in Zig, with SwiftUI and Metal on macOS, GTK and OpenGL on Linux.
`libghostty-vt` gives C or Zig programs sequence parsing and terminal state.

## How it is wired
```mermaid
flowchart TD
  APP["AppDelegate.swift"] --> CTRL["BaseTerminalController.swift"]
  CTRL --> SURF["SurfaceView.swift"]
  CTRL --> SPLIT["SplitTree.swift"]
  SURF --> CORE["vt/terminal.h"]
  CORE --> REN["vt/render.h"]
  LIB["ghostty.h"] --> VT["vt.h"]
```

## Trying it
No installation command in the README: download from the project's site.
```bash
ghostty +crash-report
```

## Cost and gotchas
Free. Crash reports stay on the machine, but contain stack memory: be careful before sending them.

## What it is not
The `libghostty` API is not yet frozen and has no published version.
Ghostty-specific sequences are being considered but not implemented.
The announced performance figures come from the authors.

## Alternatives
- Ghostling: a minimal example built on `libghostty`, to see how to integrate it.

## For you
Keep an eye on it: a solid terminal to try if yours slows you down, and `libghostty` can serve an internal command-line agent tool.
