# DependencyTrack/hyades

> **Archived companion repository** of Dependency-Track v5, mostly design documentation.

## The problem
The design of the future version 5 had to be documented alongside the code.

## What it actually does
Describes durable execution, vulnerability analysis and notifications.
`mkdocs.yml` assembles these pages with the Docker Compose quickstart, operations and the API.
Active development has moved to DependencyTrack/dependency-track.

## How it is wired
```mermaid
flowchart TD
  mk["mkdocs.yml"] --> ix["architecture/index.md"]
  ix --> de["durable-execution.md"]
  ix --> va["vulnerability-analysis.md"]
  qs["quickstart.md"] --> dc["docker-compose.quickstart.yml"]
  dc --> ops["operations/scaling.md"]
  ops --> api["openapi-v2.yaml"]
```

## Trying it
No documented command.

## Cost and gotchas
Free, Apache-2.0. Archived repository: issues and pull requests go to the main repository.

## What it is not
It is not Dependency-Track to install.
The content may be out of date.

## Alternatives
- DependencyTrack/dependency-track: repository where current development lives, to be preferred.

## For you
Skip: archived; to track dependencies, go straight to dependency-track.
