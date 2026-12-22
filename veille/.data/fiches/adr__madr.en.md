# adr/madr

> **Markdown templates** for recording a project's architecture decisions, with their rationale.

## The problem
Technical choices are made in meetings and then lost.
Six months later, nobody knows why an option was rejected.

## What it actually does
Four templates: full or minimal, with or without explanations.
You copy one into `docs/decisions`, one `nnnn-titre.md` file per decision.
The repository provides examples and a guide, published with Jekyll, with no software to run.

## How it is wired
```mermaid
flowchart TD
  U(("Auteur")) --> F["adr-template.md"]
  U --> N["adr-template-minimal.md"]
  F --> D["docs/decisions"]
  N --> D
  J["Jekyll"] --> D
  J --> E["examples.md"]
```

## Trying it
Copy `adr-template.md` into `docs/decisions`; no command is needed.
To preview the repository's documentation:
```bash
bundle install
jekyll serve --livereload
```

## Cost and gotchas
Free; writing discipline is the only real cost.
The licence is not identified by GitHub.

## What it is not
It is not a management tool: no automatic index, no enforced check.
The value depends on how regularly the team fills them in.

## Alternatives
None named in the README.

## For you
Adopt: tracing why a given model, metric or storage was chosen helps anyone taking over an AI project.
