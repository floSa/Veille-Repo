# TheOdinProject/theodinproject

> **Web application for a free full-stack development curriculum**, aimed at learners.

## The problem
Beginners struggle to find an ordered path leading to an employable portfolio.

## What it actually does
A Rails application: routes lead to controllers, then to models, views and components.
Lessons come from a separate curriculum repository, imported via `lib/seeds` and `lib/kramdown`.
Tests cover components, models, requests and system flows.

## How it is wired
```mermaid
flowchart TD
  ROUTES["config/routes"] --> CTL["app/controllers"]
  CTL --> MOD["app/models"]
  MOD --> DB["db/schema.rb"]
  CTL --> VIEW["app/views"]
  VIEW --> COMP["app/components"]
  SEED["lib/seeds"] --> DB
  SPEC["spec/"] --> CTL
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Hosting your own instance requires Ruby and Rails, with no instructions in the README.

## What it is not
This repository is not the lesson content.
The curriculum targets the web (Ruby, JavaScript, React, SQL), not data or ML.

## Alternatives
None named in the README.

## For you
Skip for data; possibly a model of a well-tested Rails application.
