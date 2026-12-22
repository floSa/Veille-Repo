# conaticus/FileExplorer

> **Desktop file explorer** in Rust and Tauri, with indexed search and SFTP access.

## The problem
File search in native explorers is slow on large volumes.
Managing remote files requires a second tool.

## What it actually does
React interface and Rust backend: fuzzy search with an ART tree and LRU cache, copy, move, delete, SFTP, permissions, MD5, SHA2 and CRC32 checksums, preview and file templates.

## How it is wired
```mermaid
flowchart TD
  app["src/App.jsx"] --> prov["src/providers"]
  prov --> hooks["src/hooks"]
  hooks --> util["fileOperations.js"]
  util --> main["src-tauri/src/main.rs"]
  main --> err["error_handling.rs"]
```

## Trying it
```bash
cargo install tauri-cli
cargo tauri build
cargo tauri dev
cargo test --features full
```

## Cost and gotchas
Compilation from source with Node and Rust; the installers have problems according to the README.
The speed figures are the authors' own, on 170,000 paths.

## What it is not
It is not a ready-to-use replacement: real-time watching and indexing progress are announced, not delivered.
The last push is more than a year old.

## Alternatives
Not documented: the README only compares with Windows Explorer.

## For you
Skip, because the project is stalled and has to be compiled by hand; the ART indexing with cache remains a readable example if you write a local search.
