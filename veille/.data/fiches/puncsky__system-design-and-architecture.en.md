# puncsky/system-design-and-architecture

> **Illustrated guide to system design**, for engineers preparing for interviews or architecture work.

## The problem
Knowledge about large systems is scattered and hard to tie to a method.

## What it actually does
Case studies in four steps (requirements, diagram, components, limits) and theory sheets.
Recent additions on agents and the LLM inference stack.
English and Chinese.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> SU["SUMMARY.md"]
  SU --> EN["en/"]
  SU --> ZH["zh-CN/"]
  MK["Makefile"] --> CB["scripts/check-book.py"]
  CB --> EN
  CB --> ZH
```

## Trying it
No command documented; read it directly.

## Cost and gotchas
Free to read. No license declared: no reuse of the texts. The 2nd edition is in progress.

## What it is not
Not a complete course: business API design and object design are out of scope.

## Alternatives
None named as an alternative.

## For you
Worth skimming for the chapters on LLM inference, agents, recommendation and fraud, useful to an ML engineer.
