# mozilla-mobile/firefox-ios

> **Source code of the Firefox and Focus browsers for iOS.**

## The problem
A privacy-respecting mobile browser must have auditable code.

## What it actually does
Swift monorepo for both applications, with shared `BrowserKit` packages and Mozilla Rust components. Builds and tests via Taskcluster and Bitrise.

## How it is wired
```mermaid
flowchart TD
  FX["firefox-ios/Client"] --> BK["BrowserKit"]
  FX --> MRC["MozillaRustComponents"]
  FX --> SH["firefox-ios/Shared"]
  FC["focus-ios/Blockzilla"] --> BK
  BR["bitrise/common.yml"] --> FX
```

## Trying it
No command block: clone, check `xcode-select -p`, then follow the projects' READMEs.

## Cost and gotchas
Free. You need a Mac with Xcode.

## What it is not
Not the Gecko engine according to this README, nor desktop or Android Firefox.

## Alternatives
None named in the README.

## For you
Useful only for studying a large Swift codebase; unrelated to data.
