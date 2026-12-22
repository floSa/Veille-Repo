# rust-lang/rfcs

> **Design proposals for the Rust language**, with the process that gets them accepted.

## The problem
Major changes without a common framework blur a language's direction.

## What it actually does
Archives RFCs in Markdown in `text/`.
Describes when an RFC is required and how to submit it.
Ten-day final comment period before the sub-team's decision.
Publishes it all as an mdBook book.

## How it is wired
```mermaid
flowchart TD
  PR["pull request"] --> TXT["text/"]
  TXT --> GEN["generate-book.py"]
  CFG["book.toml"] --> MDB["mdBook"]
  GEN --> MDB
  MDB --> PAGES["GitHub Pages"]
```

## Trying it
No command documented: you fork the repository, copy `0000-template.md` to `text/0000-my-feature.md` and open a pull request.

## Cost and gotchas
Free. Writing an RFC requires prior consensus work on Zulip or the forum.

## What it is not
It is not the language documentation.
An active RFC guarantees neither implementation nor an identical final version.

## Alternatives
None named in the README.

## For you
Worth watching as a model of a written decision process; no direct use outside Rust.
