# raphamorim/rio

> **Terminal written in Rust with GPU rendering, designed to run on many systems.**

## The problem
Not detailed by the README: having the same terminal from one system to another.

## What it actually does
From the code, connects a PTY to a VT emulation then draws the result with the `sugarloaf` engine.
The README shows pane splitting, a CRT effect and background blur.
A C API (`librio`) and a wasm target exist in the repo.

## How it is wired
```mermaid
flowchart TD
  RT["frontends/rioterm"] --> BK["rio-backend"]
  BK --> VT["rio-vt"]
  BK --> TTY["teletypewriter"]
  VT --> GRID["rio-grid"]
  RT --> SUG["sugarloaf"]
  RT --> WIN["rio-window"]
```

## Trying it
No command documented in the README; the documentation is at rioterm.com.

## Cost and gotchas
Free under MIT. Building requires Rust 1.99.1 at minimum.

## What it is not
Not a documented remote session multiplexer, nor a shell.

## Alternatives
No alternative named in the README.

## For you
Try it out of curiosity if your terminal limits you; the README alone is not enough to justify switching.
