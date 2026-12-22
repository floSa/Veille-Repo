# christopheradams/elixir_style_guide

> **Community style guide** for the Elixir language, for developers of that language.

## The problem
Without shared conventions, a team's Elixir code becomes heterogeneous and more painful to review.

## What it actually does
A single document, `README.md`, covering formatting, expressions, naming, comments, modules, documentation, typespecs, structs, exceptions and tests.
Each rule is illustrated with preferred and non-preferred examples.
Formatting rules are applied automatically by the official formatter.
Translations exist, including French.

## How it is wired
Simplified diagram based on the described architecture.
```mermaid
flowchart TD
  PR["Pull request"] --> CONTRIB["CONTRIBUTING.md"]
  CONTRIB --> RD["README.md"]
  READER["Lecteur"] --> RD
  RD --> CODE["Code Elixir"]
  RAKE["Rakefile"] --> RD
```

## Trying it
Nothing to install. One command cited in the guide:
```bash
git config --global core.autocrlf true
```

## Cost and gotchas
GitHub detects no license; the README points to a Creative Commons link to be confirmed.
Last push in May 2024.

## What it is not
Not a linter: nothing is checked automatically by this repository.
The section on regular expressions is empty.

## Alternatives
- Aleksei Magusev's Elixir Style Guide: close to the conventions of Elixir core.
- Credo's Elixir Style Guide: enforced by the Credo static analysis tool.

## For you
Skip: only useful if you write Elixir, a language outside your data and AI stack.
