# BurntSushi/ripgrep

> **Recursive regex search** through directories, respecting gitignore.

## The problem
Searching a repository with grep also walks dependencies, binaries and ignored files.

## What it actually does
By default `rg` skips gitignored, hidden and binary files, and filters by file type.
It reads compressed files, accepts preprocessors, outputs JSON and offers PCRE2 as an option.
Parallel traversal and Rust's regex engine.

## How it is wired
```mermaid
flowchart TD
  main["main.rs"] --> parse["parse.rs"]
  main --> walk["walk.rs"]
  walk --> ignore["gitignore.rs"]
  main --> worker["search.rs"]
  worker --> searcher["searcher/mod.rs"]
  searcher --> regex["regex/lib.rs"]
  worker --> printer["printer/lib.rs"]
```

## Trying it
```bash
sudo apt-get install ripgrep
cargo install ripgrep
rg -n -w '[A-Z]+_SUSPEND'
```

## Cost and gotchas
Free, MIT or Unlicense. Automatic filtering can hide a result: `rg -uuu` turns it off. The Debian version may be old.

## What it is not
Not POSIX-compliant nor available everywhere: in portable scripts, keep grep. Look-around and backreferences require `-P`.

## Alternatives
- dandavison/delta: not a replacement, a viewer for `rg --json` output.

## For you
Have it on every machine: searching an ML repository without digging through environments and ignored data saves time every day.
