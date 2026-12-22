# github/india

> **Page** of GitHub resources for the developer community in India.

## The problem
Local programmes, events and projects are scattered.

## What it actually does
Gathers links on grants, students, startups and meetups. Projects and maintainers proposed in YAML are validated by a script before feeding a site.

## How it is wired
```mermaid
flowchart TD
  C["CONTRIBUTING.md"] --> P["data/open-source/projects.yml"]
  V["website-pr-validation.rb"] --> P
  P --> W["website"]
  MT["maintainers.yml"] --> W
  R["README.md"] --> S["Students et Startups"]
```

## Trying it
No documented command: everything is read on GitHub.

## Cost and gotchas
Free. Some information is dated (GitHub Universe 2022).

## What it is not
Neither software nor an exhaustive list of Indian projects.

## Alternatives
not documented

## For you
Skip: of interest only to the Indian community, with no technical content.
