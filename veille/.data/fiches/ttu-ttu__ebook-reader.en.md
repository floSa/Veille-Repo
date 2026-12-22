# ttu-ttu/ebook-reader

> Web e-book reader, designed for learners of Japanese.

## The problem
Reading Japanese with a hover dictionary requires text in the browser, with vertical layout and reading tracking.

## What it actually does
It opens EPUB, HTMLZ and plain text, in continuous or paginated reading, horizontal or vertical, compatible with dictionary extensions such as Yomitan. It handles bookmarks, a library, statistics, goals and GDrive, OneDrive or local sync, offline.

## How it is wired
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> WEB["apps/web"]
  COMPOSE["docker-compose.yml"] --> DOCK["apps/web/Dockerfile"]
  DOCK --> WEB
  ESL["eslint.config.js"] --> WEB
  PRE[".husky/pre-commit"] --> ESL
  MSG[".husky/commit-msg"] --> LINT[".commitlintrc.yaml"]
```

## Trying it
No command documented in the README; the reader is hosted at https://reader.ttsu.app.

## Cost and gotchas
Free, BSD-3-Clause. Data is stored in the browser; deleting a book erases its bookmark.

## What it is not
The project is in maintenance-only mode, so do not expect quick replies. Languages other than Japanese may work poorly.

## Alternatives
None named in the README.

## For you
Skip unless you read Japanese: unrelated to data.
