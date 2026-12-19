# KKKKhazix/khazix-skills

> Seven open-source agent skills, Chinese README: multi-model, goals, disk cleanup, research.

## The problem
A lone agent writes, reviews and validates its own work, and receives vague goals that make it drift for hours.

## What it actually does
Seven skills: agent-cast (calls other installed agents, such as Codex or Gemini CLI, for opinions, review or isolated work), leader (turns a vague idea into a specification for `/goal`), storage-analyzer (disk scan with a three-level HTML report), aihot (AI news from aihot.news without an API key), neat-freak (aligns docs, CLAUDE.md and memory), hv-analysis (research report as PDF), khazix-writer (personal writing style).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  H["Agent hôte (Claude Code, Codex)"] --> SK["skills du dépôt"]
  SK --> AC["agent-cast"]
  AC --> O["autres agents (Gemini CLI, Codex...)"]
  SK --> L["leader"]
  L --> G["/goal"]
  SK --> SA["storage-analyzer"]
```

## Trying it
```bash
/plugin marketplace add KKKKhazix/khazix-skills
/plugin install khazix-skills@khazix-skills
```

## Cost and gotchas
Free. agent-cast requires Python 3.9 or later, and the other agents' CLIs installed and logged in (their subscriptions remain your expense). The catalog declares no license; the README says MIT, but the catalog's identity prevails.

## What it is not
Not a standalone tool: you need an agent that reads the skills. agent-cast is not strong isolation: do not use it on unknown code. Docs in Chinese.

## Alternatives
No alternative named in the README.

## For you
Worth watching: leader and agent-cast are useful ideas for framing long agent tasks, but the whole is personal and the license needs confirming.
