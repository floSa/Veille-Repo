# ruffle-rs/ruffle

> **Flash emulator** in Rust, for desktop and browser, to replay old SWF content.

## The problem
Since Flash was abandoned, SWF games and animations have become unreadable.

## What it actually does
Reads SWF files, runs ActionScript 1, 2 and 3 and renders through several backends. The same core serves desktop and web in WebAssembly. Tools analyze batches of SWF files and export PNG captures.

## How it is wired
```mermaid
flowchart TD
  SW["swf/src"] --> CO["core/src avm1 avm2"]
  CO --> RE["render"]
  CO --> DE["desktop/src"]
  CO --> WB["web/src"]
  TS["tests/tests"] --> CO
  EX["exporter/src"] --> CO
```

## Trying it
```bash
cargo run --release --package=ruffle_desktop -- test.swf
```

## Cost and gotchas
Free. Compiling requires stable Rust and Java; nightly builds avoid compiling.

## What it is not
Not full compatibility: the project calls itself unfinished, with many open issues.

## Alternatives
Not documented.

## For you
Skip it unless you need to replay old teaching content in Flash, off topic for data and AI.
