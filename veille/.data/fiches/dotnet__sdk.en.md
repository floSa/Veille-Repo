# dotnet/sdk

> **Core of the dotnet CLI and the MSBuild tasks for creating .NET projects.**

## The problem
Without a common SDK, the CLI and Visual Studio would build projects differently.

## What it actually does
It contains the dotnet command, the MSBuild tasks and the project templates.
Analyzers and compatibility checks are part of the sources.
The installed SDK includes the runtime and the tools.

## How it is wired
```mermaid
flowchart TD
  CLI["src/Cli"] --> TE["src/TemplateEngine"]
  CLI --> TASK["src/Tasks"]
  TE --> FEED["template_feed"]
  TASK --> COMP["src/Compatibility"]
  CLI --> TESTS["test/dotnet.Tests"]
  ENG["eng"] --> CLI
```

## Trying it
```bash
dotnet build
```

## Cost and gotchas
Free; building the repository follows a developer guide and the eng\dogfood.cmd script.

## What it is not
Not the repository for the dotnet-install scripts nor the Visual Studio project system.

## Alternatives
No alternative named in the README.

## For you
Skip it as a repository: you install the published SDK without needing to read its sources.
