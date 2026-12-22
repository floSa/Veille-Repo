# tqbf/mdv

> **Native Markdown reader for macOS with history, search, table of contents and bookmarks.**

## The problem
The Markdown readers the author tested did not offer in-text search.

## What it actually does
Displays Markdown with swift-markdown-ui, keeps a history of viewed files, searches within text, shows a sidebar table of contents and bookmarks. Code is highlighted by tree-sitter and Mermaid is rendered. Written with code assistants.

## How it is wired
```mermaid
flowchart TD
  APP["mdvApp.swift"] --> CV["ContentView.swift"]
  CV --> HIST["HistoryManager.swift"]
  HIST --> DB["Database.swift"]
  CV --> CODE["CodeRenderer.swift"]
  CODE --> GRAM["Grammars/"]
  CV --> MER["MermaidRenderer.swift"]
```

## Trying it
```bash
make
```

## Cost and gotchas
macOS and the Apple build tools; a release is also downloadable. No license declared.

## What it is not
It is not an editor. The README presents a quickly made project, with no maintenance commitment.

## Alternatives
None named: swift-markdown-ui is the rendering building block, not a competitor.

## For you
Skip, since this is a Mac-specific reading comfort, with no license to reuse it.
