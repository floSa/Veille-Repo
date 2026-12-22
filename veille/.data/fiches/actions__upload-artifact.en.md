# actions/upload-artifact

> **GitHub Action that uploads files** from a workflow as artifacts, for CI teams.

## The problem
Files produced by a job disappear when it ends and do not pass from one job to another.

## What it actually does
Uploads a file, folder or pattern as an artifact, with adjustable compression.
Artifacts are immutable, with retention from 1 to 90 days.
Returns an identifier, URL and SHA-256 digest.
A second action merges artifacts.

## How it is wired
```mermaid
flowchart TD
  ACT["action.yml"] --> IDX["src/upload/index.ts"]
  IDX --> IN["input-helper.ts"]
  IDX --> UP["upload-artifact.ts"]
  UP --> SE["shared/search.ts"]
  UP --> SH["shared/upload-artifact.ts"]
  MER["merge-artifacts.ts"] --> SH
```

## Trying it
No shell command: add the step to the workflow.
```yaml
- uses: actions/upload-artifact@v7
  with:
    name: my-artifact
    path: path/to/artifact/
```

## Cost and gotchas
Storage subject to the GitHub quota; 500 artifacts maximum per job.
File permissions are lost (use `tar`). Several jobs cannot write the same artifact.

## What it is not
Not a model registry nor durable storage.
The repository does not accept contributions.

## Alternatives
- actions/download-artifact: a complement to retrieve artifacts, not a substitute.

## For you
Adopt it: a standard building block to keep test reports or metrics in an MLOps pipeline on GitHub.
