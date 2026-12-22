# deusyu/harness-engineering

> **Study dossier in Chinese** on designing environments for coding agents.

## The problem
Writing on agent harnesses is scattered, and it is unclear what to apply to your own repository.

## What it actually does
Gathers concept notes, reflections, a Ralph demo, 40 translations and article summaries. Core ideas: the repository as source of truth, AGENTS.md as a map, rules checked by lint, continuous upkeep. A script checks the consistency of the counts.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> AG["AGENTS.md"]
  AG --> CO["concepts/"]
  AG --> WK["works/ traductions"]
  CO --> PR["practice/01-ralph-demo"]
  HK[".githooks/pre-commit"] --> CC["check-consistency.sh"]
```

## Trying it
```bash
git config core.hooksPath .githooks
bash scripts/check-consistency.sh
```

## Cost and gotchas
Free to read. The text is mostly in Chinese (an English version is linked). The figures reported come from OpenAI and are not reproduced here.

## What it is not
It is neither a tool nor an agent framework. The translations do not replace the original articles.

## Alternatives
- snarktank/ralph: a concrete agent loop to try directly.

## For you
Good material if you build with coding agents: the article list and the mechanical guardrails can be reused.
