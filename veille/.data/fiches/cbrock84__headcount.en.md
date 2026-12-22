# cbrock84/headcount

> **Agent skills organized into company departments, installable separately as plugins.**

## The problem
A generalist agent answers without a business framework or company context. Loading all skills clutters the context.

## What it actually does
16 departments and 173 skills, one plugin per department, each with an agent charter. A company profile written once is read by all. `evals/triggers` tests triggering and `scripts/` generates the marketplaces and documentation.

## How it is wired
```mermaid
flowchart TD
  SRC["sources/"] --> PLG["plugins/"]
  AG[".claude/agents"] --> TR["evals/triggers"]
  PLG --> TR
  TR --> RES["evals/results"]
  PLG --> SCR["scripts/build-listing.py"]
  SCR --> MP[".claude-plugin/marketplace.json"]
```

## Trying it
```bash
# commandes à saisir dans Claude Code
/plugin marketplace add cbrock84/headcount
/plugin install security@headcount
```

## Cost and gotchas
You need a host tool (Claude Code, Codex, Copilot, Cursor or Gemini). According to the README, the 16 departments load about 17,500 tokens upfront.

## What it is not
Not standalone software: these are instructions. The evaluations come from the author, on few criteria, and the Copilot, Cursor and Gemini steps were not tested end to end.

## Alternatives
None named in the README.

## For you
Watch for the technical and security skills, to be read before installing since no license is recorded.
