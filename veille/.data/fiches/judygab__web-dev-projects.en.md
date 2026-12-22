# judygab/web-dev-projects

> **Collection** of small React web projects, each self-contained, for learning by example.

## The problem
A beginner lacks complete, short examples to read.
The README says nothing more about the intent.

## What it actually does
The README only contains the title.
Judging by the code, each project has its own `package.json` and `src` folder.
Two have a Node server: meal ordering and portfolio.

## How it is wired
```mermaid
flowchart TD
  G["README.md"] --> F["food-ordering-app/src"]
  G --> P["personal-portfolio/src"]
  G --> R["react-form/src"]
  F --> S["food-ordering-app/server/index.js"]
  S --> D["food-ordering-app/server/db.config.js"]
  P --> PS["personal-portfolio/server.js"]
```

## Trying it
No documented command.

## Cost and gotchas
Free. Node is required, and the meal app assumes an undocumented database.
No push since July 2024: dependencies are probably dated.

## What it is not
Neither an explained tutorial nor a ready-to-deploy template.

## Alternatives
None named in the README.

## For you
Skip: front-end exercises without documentation, unrelated to data or ML.
