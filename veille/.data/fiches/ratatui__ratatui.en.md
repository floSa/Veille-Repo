# ratatui/ratatui

> **Rust crate** for building text interfaces in the terminal, dashboards included.

## The problem
Drawing interfaces in a terminal by hand, with layout and refresh, is tedious.

## What it actually does
It provides a frame-based rendering model with ready-made widgets (charts, tables, lists) and macros.
The code is split into crates: core, widgets, macros and Crossterm, Termion, Termwiz adapters.
Project templates help you get started.

## How it is wired
```mermaid
flowchart TD
  A["ratatui"] --> C["ratatui-core"]
  A --> M["ratatui-macros"]
  C --> W["ratatui-widgets"]
  A --> X["ratatui-crossterm"]
  A --> T["ratatui-termion"]
  A --> Z["ratatui-termwiz"]
  E["examples/"] --> A
```

## Trying it
```bash
cargo install --locked cargo-generate
cargo generate ratatui/templates
```

## Cost and gotchas
Free under MIT. Requires the Rust toolchain.
The event loop is still yours to write with the chosen backend.

## What it is not
Not a complete application framework, nor a library for other languages.
No graphical interface: terminal only.

## Alternatives
- Cursive: ncurses-style TUI library.
- iocraft: declarative TUI library.

## For you
Keep an eye on it: a good choice for a training or pipeline monitor in the terminal, if you write Rust.
