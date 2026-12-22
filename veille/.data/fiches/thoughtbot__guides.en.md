# thoughtbot/guides

> **Practice guides** from the thoughtbot agency, for working and coding as a team.

## The problem
Without written conventions, every code review reopens the same debates.

## What it actually does
One folder per topic: code review, security, data, production, languages, frameworks.
Fixed vocabulary: "Avoid", "Don't", "Prefer", "Use".
Covers notably Python, SQL, Postgres and Git, plus AI rules for Rails.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> PY["python/README.md"]
  RM --> CR["code-review/README.md"]
  RM --> SE["security/README.md"]
  RM --> PD["production-checklist.md"]
  RM --> RL["rails/README.md"]
  RL --> AI["rails/ai-rules/CLAUDE.md"]
```

## Trying it
No command: read directly on GitHub.

## Cost and gotchas
Free. No license declared; names and logos are trademarks.

## What it is not
Not a universal standard nor a linter. Strong emphasis on Ruby and mobile.

## Alternatives
None named in the README.

## For you
Worth watching: the code review and Python guides can inspire team or agent rules.
