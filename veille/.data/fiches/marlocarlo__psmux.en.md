# marlocarlo/psmux

> A native Windows terminal multiplexer compatible with tmux commands and configuration.

## The problem
Windows has no native tmux. You have to go through WSL or Cygwin to keep sessions and split the screen.

## What it actually does
Written in Rust on ConPTY, it handles persistent sessions, windows, panes and mouse. It reads `.tmux.conf`, tmux themes and more than 90 commands. Claude Code agent teams are displayed in panes. It also installs under the names `tmux` and `pmux`.

## How it is wired
```mermaid
flowchart TD
  C["src/cli.rs"] --> CL["src/client.rs"]
  CL --> S["src/server"]
  S --> V["crates/vt100-psmux"]
  S --> P["crates/portable-pty-psmux"]
  T["tests-rs"] --> S
```

## Trying it
```powershell
winget install psmux
psmux new-session -s work
psmux attach -t work
```

## Cost and gotchas
Free; Windows 10 or 11, PowerShell 7 recommended. The `tmux` alias may mask another installation.

## What it is not
It is not tmux itself: compatibility follows its own matrix. Useless on Linux and WSL.

## Alternatives
None named in the README.

## For you
Skip it here: same project as psmux/psmux, whose sheet is the reference.
