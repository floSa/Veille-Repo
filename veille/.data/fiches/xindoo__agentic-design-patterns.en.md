# xindoo/agentic-design-patterns

> **Chinese translation of the book Agentic Design Patterns, for AI agent designers.**

## The problem
The book on agent patterns is in English. Chinese-speaking readers need a structured, consistent version.

## What it actually does
Publishes the 21 patterns (prompt chaining, routing, reflection, tools, memory, MCP, RAG, guardrails, evaluation) and appendices. The original, translated and bilingual texts live in three folders, with glossary and tracking. A Jekyll site is online.

## How it is wired
```mermaid
flowchart TD
  orig["original"] --> chap["chapters"]
  orig --> bi["bilingual"]
  gl["glossary.md"] --> chap
  guide["translation-guide.md"] --> chap
  chap --> layout["_layouts/bilingual.html"]
  bi --> layout
```

## Trying it
No run command documented: read online at https://adp.xindoo.xyz/ .

## Cost and gotchas
Free, but the README refers to the original book's license and none is declared: study use only. The status is contradictory: "awaiting review" and "32/32 reviewed".

## What it is not
Not an agent framework nor the original work. A translation repository, with an explicit copyright reservation.

## Alternatives
No alternative named in the README.

## For you
The table of contents is a good review checklist for an agent architecture; the original folder is enough if you read English.
