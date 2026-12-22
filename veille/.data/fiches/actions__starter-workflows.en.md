# actions/starter-workflows

> **Official templates** of GitHub Actions workflows, offered when creating a pipeline.

## The problem
Writing a first CI/CD pipeline from scratch wastes time and introduces syntax errors.

## What it actually does
Provides sorted YAML files: continuous integration, deployment, automation, code scanning, Pages.
Each template comes with a `.properties.json` metadata file.
Scripts validate the data and sync to GHES.

## How it is wired
```mermaid
flowchart TD
  CI["ci/"] --> P["properties/*.json"]
  CS["code-scanning/"] --> P
  V["script/validate-data"] --> P
  S["script/sync-ghes"] --> CI
  DEP["deployments/"] --> UI["Interface Actions"]
  CI --> UI
```

## Trying it
No documented command: open the "Actions" tab of a repository and choose a template.

## Cost and gotchas
GitHub account required; execution minutes may be billed depending on the plan.
The repository no longer accepts contributions, only security and major breakage fixes.

## What it is not
Not production-ready pipelines: they are starting points.

## Alternatives
No alternative named in the README.

## For you
Watch it as a copy base for an ML project's CI, to be adapted and updated.
