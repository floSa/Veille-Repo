# wezterm/wezterm

> GPU-accelerated cross-platform **terminal**, with a built-in multiplexer, written in Rust.

## The problem
Keeping remote sessions and panes without an extra tool is awkward.

## What it actually does
Judging from the code: terminal emulation, tabs and panes, SSH and tmux domains.
A multiplexing daemon keeps sessions alive, including remotely over TLS.
Configuration is in Lua.

## How it is wired
```mermaid
flowchart TD
  CLI["wezterm CLI"] --> CL["client.rs"]
  GUI["frontend.rs"] --> CL
  CL --> M["mux/lib.rs"]
  M --> P["pty/lib.rs"]
  P --> T["terminal.rs"]
  GUI --> W["webgpu.rs"]
```

## Trying it
No command documented in the README: see wezterm.org/installation.

## Cost and gotchas
Free. Spare-time project; 1,983 open issues.

## What it is not
Not a shell or a development environment.
The README lists no features.

## Alternatives
None named in the README.

## For you
Worth trying if you live in SSH on GPU machines and want a configurable terminal with persistent sessions.
