# TheAlgorithms/Rust

> **Classic algorithms** written in Rust for teaching purposes, for learners.

## The problem
Learning an algorithm in Rust calls for readable examples.

## What it actually does
A crate with one folder per domain: sorting, graphs, dynamic programming, strings, ciphers, machine learning.
`src/lib.rs` declares the modules and `DIRECTORY.md` serves as an index.

## How it is wired
```mermaid
flowchart TD
  C["Cargo.toml"] --> L["src/lib.rs"]
  L --> S["src/sorting"]
  L --> G["src/graph"]
  L --> M["src/machine_learning"]
  D["DIRECTORY.md"] --> L
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; requires knowing Rust. The README says almost nothing about usage.

## What it is not
Not a library optimised for production.
Study implementations, not to be reused for real encryption.

## Alternatives
No alternative named in the README.

## For you
Skip: a Rust learning exercise, with no matching need in your profile.
