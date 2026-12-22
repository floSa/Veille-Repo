# kdn251/interviews

> **Java solutions and algorithm refreshers to prepare for coding interviews.**

## The problem
Revising data structures and algorithms means gathering scattered resources.
Without examples filed by technique, you redo the research every time.

## What it actually does
The README summarises data structures, sorts, graphs, bitmasks and complexity notations.
It lists online judges, practice sites, video courses and books.
The code gathers self-contained Java solutions, filed by technique, by company, by book chapter and for UVa.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> L["leetcode/"]
  R --> C["company/"]
  R --> T["cracking-the-coding-interview/"]
  R --> U["uva/"]
  L --> J["Java / JVM"]
  C --> J
```

## Trying it
No documented command: you read the README or open a Java file in an editor.

## Cost and gotchas
Free. A JVM is needed to run the files, with no build tool or tests.
The README promotes the maintainer's The Daily Byte service.

## What it is not
It is neither a library nor an application.
Some complexity tables are summaries to verify before repeating them in an interview.
The last push dates from May 2025.

## Alternatives
No alternative repository named in the README.

## For you
Skip: interview revision in Java, of little use in daily data or MLOps work, where interviews are more often in Python and system design.
