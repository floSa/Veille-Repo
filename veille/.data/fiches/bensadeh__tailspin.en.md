# bensadeh/tailspin

> **Zero-configuration terminal log file highlighter, for anyone who reads logs.**

## The problem
A raw log drowns dates, severity levels, IP addresses and identifiers in uniform text.

## What it actually does
Reads a file, standard input or a command's output, line by line.
Spots dates, numbers, IPs, URLs, UUIDs and keywords without assuming a format, and colors them.
Displays in `less` or on standard output; theme and regular expressions customizable in TOML.

## How it is wired
```mermaid
flowchart TD
  main["main.rs"] --> cli["cli/mod.rs"]
  cli --> file["file_reader.rs"]
  file --> batch["line_batcher.rs"]
  batch --> hl["highlighter.rs"]
  hl --> finders["finders"]
  finders --> merge["merge.rs"]
  merge --> render["render.rs"]
  render --> pager["pager.rs"]
```

## Trying it
```bash
brew install tailspin
cargo install tailspin
tspin application.log
kubectl logs [pod_name] --follow | tspin
tspin --exec='kubectl logs -f pod_name'
```

## Cost and gotchas
Free, MIT license. The binary is called `tspin`, not `tailspin`.
When building from source, a recent version of `less` is needed.

## What it is not
Not a log collector or search engine: it stores and aggregates nothing.
It colors; filtering goes through `less`.

## Alternatives
No alternative named in the README.

## For you
Adopt it: following a training run or pods with `kubectl logs` becomes more readable for a near-zero installation cost.
