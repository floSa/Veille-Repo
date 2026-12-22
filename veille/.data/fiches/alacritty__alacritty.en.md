# alacritty/alacritty

> **A fast, configurable OpenGL terminal emulator, for keyboard users.**

## The problem
A slow terminal gets in the way as soon as output scrolls in bulk, such as training logs.
Feature-laden terminals also duplicate what tmux or the window manager already do.

## What it actually does
It launches a shell in a pseudo-terminal, holds the grid and history, then draws it all on the GPU.
It handles search, selection, clipboard and, on Unix, an IPC channel.
Configuration goes through a TOML file watched by the program, which is not created automatically.
BSD, Linux, macOS and Windows are supported.

## How it is wired
```mermaid
flowchart TD
  CLI["cli.rs"] --> MAIN["main.rs"]
  MAIN --> EV["event.rs"]
  EV --> WIN["window_context.rs"]
  WIN --> PTY["event_loop.rs"]
  PTY --> TERM["term/mod.rs"]
  WIN --> DISP["display/mod.rs"]
  DISP --> REN["renderer/mod.rs"]
```

## Trying it
No installation command is given in the README: it points to package managers, the GitHub release binaries and a separate installation guide.

## Cost and gotchas
Free. OpenGL ES 2.0 at minimum, and Windows 10 version 1809 or later on Windows.
The project describes itself as beta, with missing features and bugs.

## What it is not
No tabs or pane splitting: the README leaves those to tmux or the window manager.
No graphical configuration editor. The speed ranking depends on your usage.

## Alternatives
- tmux/tmux: a complement cited for tabs and panes, not a replacement.

## For you
Watch: a good terminal for someone already working with tmux, but it changes nothing in the data or MLOps work itself.
