# jaywcjlove/handbook

> **Technical notebook in Chinese** on CentOS, databases, front end and tools.

## The problem
Finding practical notes on assorted tools requires gathering them together.

## What it actually does
Collects installation notes (CentOS, MySQL, Redis, Gitlab), keyboard shortcuts and link lists.
Points to the author's other repositories, including Docker, Nginx and Shell tutorials.
The site is assembled by `scripts/build.mjs`.
The author warns that accuracy is not guaranteed.

## How it is wired
```mermaid
flowchart TD
  N1["CentOS/CentOS.md"] --> D1["docs/CentOS"]
  N2["Redis notes"] --> D2["docs/Redis"]
  D1 --> CH["idoc.chapters.yml"]
  D2 --> CH
  CH --> CF["idoc.yml"]
  CF --> BD["scripts/build.mjs"]
```

## Trying it
No documented command: you read the notes.

## Cost and gotchas
No license detected: reuse not permitted by default.
Some of the notes cover old versions (CentOS 7, Swift 4.0).

## What it is not
Not verified or up-to-date documentation.
The language is Chinese.

## Alternatives
- jaywcjlove/reference: quick cheat sheets by the same author.

## For you
Skip: personal notes in Chinese, partly dated, of little value compared with official documentation.
