# psmux/psmux

> Native Windows terminal multiplexer, tmux-compatible, for developers and terminal agents.

## The problem
On Windows without WSL, closing the terminal kills the processes. No tmux-style splitting exists natively.

## What it actually does
A client talks to a session server that opens one ConPTY per pane. It reuses tmux syntax, `.tmux.conf`, themes and automation scripts. Claude Code places its teammate agents in separate panes there.

## How it is wired
```mermaid
flowchart TD
  C["src/cli.rs"] --> CL["src/client.rs"]
  CL --> S["src/server"]
  S --> V["crates/vt100-psmux"]
  S --> P["crates/portable-pty-psmux"]
  K["scripts"] --> L["choco-pkg et scoop"]
```

## Trying it
```powershell
cargo install psmux
psmux new-session -s work
psmux ls
claude
```

## Cost and gotchas
Free; Windows 10 or 11. The build Docker image exposes SSH with an example password that must be changed.

## What it is not
It is not a tmux port or a terminal emulator. It brings nothing on Linux.

## Alternatives
None named in the README.

## For you
Watch it: handy for long training runs or agents on a Windows machine outside WSL.
