# mrmlnc/fast-glob

> **File search by glob patterns for Node.js developers.**

## The problem
Walking a directory tree and filtering by patterns by hand is slow and error-prone.
The differences between Windows and Posix complicate paths.

## What it actually does
Promise, synchronous and stream APIs, with multiple and negative patterns.
Matching via micromatch, arbitrary result order.
Depth, symbolic link, abort and object mode options.

## How it is wired
```mermaid
flowchart TD
  idx["src/index.ts"] --> set["src/settings.ts"]
  idx --> prov["src/providers"]
  prov --> read["src/readers"]
  prov --> util["src/utils"]
  tests["src/tests"] --> idx
```

## Trying it
```bash
npm install fast-glob
```

## Cost and gotchas
Free; always use forward slashes in patterns, even on Windows.
The order of patterns is not respected.

## What it is not
It is not an exact replacement for node-glob: `root`, `nosort` and `realpath` are missing.
It is not a command-line tool.

## Alternatives
- node-glob: compared in the README, with its own options.

## For you
Ignore as a watch topic: a Node utility dependency, which you will pick up when needed in a JavaScript script.
