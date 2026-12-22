# clap-rs/clap

> Command-line **argument parser** for Rust programs.

## The problem
Writing option parsing, help and errors by hand is repetitive.

## What it actually does
Defines a parser through a builder API or a derive macro.
`clap_lex` splits the arguments, `clap_builder` interprets them.
Companion crates generate shell completions and man pages.

## How it is wired
```mermaid
flowchart TD
  LEX["clap_lex"] --> B["clap_builder"]
  B --> C["clap"]
  D["clap_derive"] --> C
  B --> CO["clap_complete"]
  B --> M["clap_mangen"]
```

## Trying it
```bash
cargo add clap
```

## Cost and gotchas
Free, dual Apache-2.0 or MIT license. You need a Rust project.

## What it is not
Not an interactive interface library.
Useless outside Rust.

## Alternatives
No alternative named in the README.

## For you
Skip as long as you do not write Rust; for Python scripts, the standard library or Typer meet the same need.
