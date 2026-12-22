# RinDig/icm-architect

> **Agent skill that designs or restructures folders serving as an agent's architecture.**

## The problem
Multi-agent flows become opaque: you can see neither the state nor the context loaded at each step.

## What it actually does
Offers a method where numbered folders give the sequence, the hierarchy bounds the context and Markdown carries the state. Two modes: build a workspace or restructure the existing one with a migration plan submitted for validation. Python scripts check links and citations.

## How it is wired
```mermaid
flowchart TD
  SK["SKILL.md"] --> CORE["references/core.md"]
  SK --> FORMS["references/forms.md"]
  FORMS --> B["bundle-from-sources.md"]
  B --> Q["scripts/quotes.py"]
  CORE --> L["scripts/links.py"]
  SK --> IDX["scripts/index.py"]
```

## Trying it
No shell command documented: copy the `icm-architect/` folder into `~/.claude/skills/` then ask "ICM this".

## Cost and gotchas
Free; model consumption is still on you. The folder name must remain `icm-architect`.

## What it is not
Not an executable orchestrator. The README gives no comparative measurement against a multi-agent framework.

## Alternatives
None named in the README.

## For you
Worth a try on a document pipeline: the file-based structure is inspectable and dependency-free, but unevaluated.
