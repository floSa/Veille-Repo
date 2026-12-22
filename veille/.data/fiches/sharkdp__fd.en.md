# sharkdp/fd

> **File search command**, a simple alternative to `find`, for anyone working in a terminal.

## The problem
`find`'s syntax is verbose, and by default it digs into hidden or ignored folders that drown the results.

## What it actually does
Searches by regular expression or glob, walking directories in parallel.
Ignores hidden files and those in `.gitignore` by default, with smart case.
Filters by type, extension, size, date or owner.
Runs a command per result (`-x`) or a single one on all of them (`-X`).

## How it is wired
```mermaid
flowchart TD
  MAIN["main.rs"] --> CLI["cli.rs"]
  MAIN --> CFG["config.rs"]
  MAIN --> WALK["walk.rs"]
  CFG --> FILT["filtres"]
  WALK --> OUT["output.rs"]
  WALK --> EXEC["exec/mod.rs"]
```

## Trying it
```bash
apt install fd-find
cargo install fd-find
fd -e md
fd -H -E .git
```

## Cost and gotchas
On Debian and Ubuntu, the binary is called `fdfind`: add a symlink. Building from source requires Rust 1.90 or later.

## What it is not
Not a complete replacement for `find`, as the README admits. It does not search file contents, and `-X rm` deletes without asking.

## Alternatives
No competitor named apart from `find`; ripgrep is cited as a complement for searching contents.

## For you
Adopt it: quickly finding a notebook or a checkpoint in a tree of projects costs nothing to install.
