# agarrharr/awesome-cli-apps

> **A categorised list of command-line applications**, for anyone looking for a terminal tool.

## The problem
Finding the right terminal utility for a task means digging through many scattered repositories.

## What it actually does
Sorts tools by category in `readme.md`: development, devops, databases, data manipulation, files, search, network, productivity. A `check-for-deprecation.sh` script spots obsolete entries.

## How it is wired
Simplified diagram drawn from the five-file repository.
```mermaid
flowchart TD
  CT["contributing.md"] --> RM["readme.md"]
  AG["AGENTS.md"] --> RM
  DEP["check-for-deprecation.sh"] --> RM
  CL["auto-close-prs"] --> CT
```

## Trying it
No documented command: the list is read directly.

## Cost and gotchas
Free to browse. No licence declared and repository marked as archived: no new entries to expect. Each listed tool has its own licence.

## What it is not
Not a package manager or a comparison: one line per tool, with no assessment. Being in the list says nothing about maintenance.

## Alternatives
Not documented.

## For you
Browse once for the data and search sections (visidata, jq, ripgrep), with no follow-up since the repository is archived.
