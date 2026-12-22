# itshen/learn-ai

> Course in Chinese, as HTML slides, on AI products, for product managers.

## The problem
Understanding LLMs, agents and putting them into production requires gathering scattered sources.

## What it actually does
Seven parts and an appendix: 54 topics, more than 180 interactive slides.
Covers context, prompt injection, agents, RAG with Milvus, costs, tool evaluation and analysis of Grok Build.
Each page is a self-contained HTML file.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> SL["slides/"]
  PG["slides/playground"] --> SL
  DS["docs/seo-geo"] --> BS["build-seo-foundations.py"]
  BS --> SL
  SN["sync-seo-nav.mjs"] --> SL
  CK["check-seo-geo.py"] --> SL
```

## Trying it
No command: open `slides/home.html` or `slides/learn.html` in a browser.

## Cost and gotchas
Content in Chinese; AGPL-3.0 requires attribution and sharing of derived versions.

## What it is not
It is not a course with runnable code nor an in-depth engineering reference.

## Alternatives
No alternative named in the README.

## For you
Worth watching if you read Chinese: the path through context, agents and costs can feed internal training.
