# ryoppippi/ccusage

> **Usage and cost reports** for AI coding tools, built from their local logs.

## The problem
People often don't know how many tokens and how much money their code assistants consume.

## What it actually does
Based on the code: a Rust core reads the logs through adapters, is compiled into per-platform binaries and distributed by a CLI in `apps/ccusage`. The README itself only points to another file.

## How it is wired
```mermaid
flowchart TD
  AD["rust/adapters"] --> CR["rust/crates"]
  CR --> PK["packages binaires"]
  PK --> APP["apps/ccusage"]
  NX["flake.nix"] --> APP
  APP --> DOC["docs/guide"]
```

## Trying it
No command documented in the provided README.

## Cost and gotchas
Local tool; the license is not identified by GitHub, read it before integrating. The displayed costs come from the logs, not from the bill.

## What it is not
Not a spending limiter or a team dashboard, going by the available information.

## Alternatives
Not documented.

## For you
Keep an eye on it and test it, since tracking your code agents' consumption is directly useful, after reading the full documentation.
