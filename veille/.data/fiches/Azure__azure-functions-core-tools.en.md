# Azure/azure-functions-core-tools

> **Local command for developing Azure Functions**, before deploying to the Microsoft cloud.

## The problem
Testing a serverless function only in the cloud makes debugging slow.

## What it actually does
The `func` command creates, runs, tests and debugs functions locally. Version 4 is self-contained and cross-platform.

## How it is wired
```mermaid
flowchart TD
  SLN["Azure.Functions.Cli.sln"] --> CLI["src/Cli"]
  SLN --> H["src/CoreToolsHost"]
  SLN --> A["src/ArtifactAssembler"]
  T["test/Cli"] --> CLI
  CI["eng/ci"] --> A
  A --> D["docker/Dockerfile"]
```

## Trying it
```bash
npm i -g azure-functions-core-tools@4
func --help
```

## Cost and gotchas
The tool is free; execution in Azure is billed. Telemetry enabled by default: set `FUNCTIONS_CORE_TOOLS_TELEMETRY_OPTOUT=1`. 681 open issues.

## What it is not
Not an emulator of all of Azure, nor useful for other providers. Version 1 remains Windows-only.

## Alternatives
No alternative named in the README.

## For you
Watch it if your models or pipelines are served by Azure Functions: indispensable in that case, useless otherwise.
