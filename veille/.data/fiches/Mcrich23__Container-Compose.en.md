# Mcrich23/Container-Compose

> Swift **CLI** running Compose files with Apple Container, for Mac developers.

## The problem
Apple Container does not read Docker Compose files, which prevents running an existing multi-service stack.

## What it actually does
Reads `docker-compose.yml` and `.env`, orders services by their dependencies.
Creates and starts the containers, with volumes and networks; `up`, `build` and `down` subcommands.
Support is described as limited.

## How it is wired
```mermaid
flowchart TD
  APP["Application.swift"] --> UP["ComposeUp.swift"]
  APP --> DOWN["ComposeDown.swift"]
  UP --> PROJ["ComposeProject.swift"]
  PROJ --> DC["DockerCompose.swift"]
  DC --> SVC["Service.swift"]
  UP --> AC["Apple Container"]
  DOWN --> AC
```

## Trying it
```sh
brew update
brew install container-compose
container-compose up
```

## Cost and gotchas
Free, requires a Mac with Apple Container. DNS is not configured automatically on macOS 15: prefer macOS 26.

## What it is not
Not a wrapper around Docker or Docker Compose.
Compose compatibility is only partial.

## Alternatives
Not documented in the README.

## For you
Watch it if you develop on a Mac with AI service stacks, since it avoids Docker Desktop but remains partial.
