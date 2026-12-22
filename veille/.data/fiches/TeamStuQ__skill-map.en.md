# TeamStuQ/skill-map

> **Skill maps in Chinese** by IT job role, to guide your learning.

## The problem
You do not know which concepts to learn, or in what order, for a technical job.

## What it actually does
One Markdown file per domain (machine learning, big data, DevOps, languages) with mind maps as images.
A table in the README links to each map and resources.
A small web page lets you browse them.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> ML["data/map-MachineLearning.md"]
  R --> DV["data/map-DevOps.md"]
  R --> PY["data/map-DevLang-Python.md"]
  X["xmind/"] --> P["Preview PNG"]
  P --> R
  G["gulpfile.js"] --> H["index.html"]
```

## Trying it
No documented command: read the files on GitHub.

## Cost and gotchas
CC-BY-NC-SA 4.0: commercial reuse requires permission. Last push in early 2023.

## What it is not
Not a course nor a validated curriculum: each map reflects its author's opinion.
Dated content.

## Alternatives
not documented

## For you
Skip it: old maps in Chinese, of little use given how fast AI is moving.
