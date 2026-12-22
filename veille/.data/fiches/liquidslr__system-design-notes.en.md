# liquidslr/system-design-notes

> **Reading notes** on system design, for preparing interviews or revising.

## The problem
System design books take a long time to reread.
You want to quickly find the reasoning behind a case.

## What it actually does
Summarises the two volumes of "System Design Interview", one folder per chapter.
Goes from the basics (scaling, estimation) to the building blocks then the cases: YouTube, S3-like storage, payment.
Adds links to engineering articles.

## How it is wired
```mermaid
flowchart TD
  R["Readme.md"] --> S["01. Scaling"]
  S --> F["03. System Design Framework"]
  F --> L["04. Rate Limiter"]
  L --> K["06. Key-Value Store"]
  K --> M["19. Distributed Message Queue"]
  M --> O["24. S3-like Object Storage"]
```

## Trying it
No documented command: you read the files or the linked site.

## Cost and gotchas
Free. The README says the notes are still being written.
No licence, and the content derives from a copyrighted book.

## What it is not
Not the book, nor a production reference.
No runnable code.

## Alternatives
No alternative named in the README.

## For you
Worth watching: the chapters on message queues and event aggregation help when designing a data platform.
