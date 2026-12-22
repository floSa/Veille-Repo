# brave/adblock-rust

> **Brave's ad blocking engine, reusable in Rust, Node or WASM.**

## The problem
Applying thousands of filtering rules to every request has to stay fast.
Rewriting the syntax of existing lists is costly.

## What it actually does
It parses lists into network and cosmetic rules, compiled to flatbuffers.
It handles hosts syntax, uBlock Origin extensions and conversion to the iOS content blocking format.
Rust, npm and Python (community) bindings.

## How it is wired
```mermaid
flowchart TD
  lst["src/lists.rs"] --> nf["filters/network.rs"]
  nf --> fb["fb_network_builder.rs"]
  eng["src/engine.rs"] --> blk["src/blocker.rs"]
  blk --> fb
  eng --> cos["cosmetic_filter_cache.rs"]
  js["js/src/lib.rs"] --> lib["src/lib.rs"]
  lib --> eng
```

## Trying it
No documented command: the README points to docs.rs and the Rust and NodeJS examples.

## Cost and gotchas
Free, MPL-2.0 license; the filter lists are not described as provided.
The engine is single-threaded by default.

## What it is not
It is not a ready-to-install browser extension.
It is not a proxy: it decides, the integration is left to you.

## Alternatives
No alternative named in the README.

## For you
Watch it: useful if you collect web pages and want to filter ads and trackers in a pipeline, via the community Python binding.
