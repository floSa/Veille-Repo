# apache/incubator-answer

> **Self-hosted question and answer platform**, for teams and communities.

## The problem
Answers to the same questions get lost in messaging apps.

## What it actually does
A React front end calls a Go back end organised into controllers, services and data repositories.
Plugins extend the features.
Deployment through a Docker image or Helm chart.

## How it is wired
```mermaid
flowchart TD
  UI["ui/src"] --> CTRL["internal/controller"]
  MAIN["cmd/main.go"] --> CTRL
  CTRL --> SVC["internal/service"]
  SVC --> REPO["internal/repo"]
  SVC --> PLUG["plugin/"]
  CHART["charts/"] --> MAIN
```

## Trying it
```bash
docker run -d -p 9080:80 -v answer-data:/data --name answer apache/answer:2.0.2
```

## Cost and gotchas
Free. Compiling requires Go 1.23, Node 20 and pnpm 9. Plan backups of the data volume.

## What it is not
Not an AI assistant that answers on its own.
Not a documentation wiki.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: a sober option for capturing a data team's knowledge, quick to try in Docker.
