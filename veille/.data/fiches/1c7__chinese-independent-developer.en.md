# 1c7/chinese-independent-developer

> **A list in Chinese of projects released by Chinese independent developers.**

## The problem
It is hard to know what other developers are building in their spare time.
Small products get little visibility.

## What it actually does
The README sorts projects by date added, with author, status and short description.
Sub-lists separate tools for programmers, games and previous years.
Additions are made by pull request or issue; an agent skill helps process contributions.

## How it is wired
```mermaid
flowchart TD
  C["Contributeurs"] --> R["README.md"]
  S["SKILL.md"] --> P["precedents.md"]
  S --> REP["scripts/reply.py"]
  S --> R
  L[".agents/skills"] --> S
```

## Trying it
No command documented: you browse the list.

## Cost and gotchas
The list is free, but many of the listed products are paid or credit-based.
Some entries concern security tools or unverified services: be careful before installing.

## What it is not
Not a tested selection: the descriptions come from the authors.
The main version excludes developer tools, which are moved to a sub-list.
No licence is declared.

## Alternatives
No external alternative list named; the repository has its own programmer and game sub-pages.

## For you
Skip it: a watch on consumer products in Chinese, with little usable data or AI material.
