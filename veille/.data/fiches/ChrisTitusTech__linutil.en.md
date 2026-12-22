# ChrisTitusTech/linutil

> **Terminal toolbox** to install and tune a Linux machine, on any distribution.

## The problem
Setting up a fresh Linux forces you to dig up the same commands for each distribution.

## What it actually does
A Rust interface reads `tabs.toml` and lists shell scripts sorted by tab.
You pick an entry, the script runs.
A TOML file lets you chain commands without confirmation.

## How it is wired
```mermaid
flowchart TD
  main["tui/src/main.rs"] --> state["tui/src/state.rs"]
  state --> run["running_command.rs"]
  state --> lib["core/src/lib.rs"]
  lib --> conf["core/src/config.rs"]
  conf --> tabs["core/tabs/tabs.toml"]
  tabs --> scripts["applications-setup"]
```

## Trying it
```bash
curl -fsSL https://christitus.com/linux | sh
cargo install linutil_tui
linutil --config /path/to/example_config.toml
```

## Cost and gotchas
Free. The main command runs a remote script that modifies the system: read it first.

## What it is not
It is not a declarative or reproducible configuration manager.
The project describes itself as in active development, with possible issues.

## Alternatives
None named in the README.

## For you
Skip it: for reproducible work machines, a Dockerfile or a versioned in-house script is safer.
