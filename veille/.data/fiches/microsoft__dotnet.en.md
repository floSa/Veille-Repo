# microsoft/dotnet

> **Entry page** to .NET projects and release notes, for .NET developers.

## The problem
The .NET ecosystem is spread across many repositories, hard to find.

## What it actually does
Gathers the .NET Framework release notes, breaking changes and known issues.
Lists the open-source projects (.NET, ASP.NET Core, ML.NET, Roslyn, etc.) and free services for open source.
A generator produces the indexes.

## How it is wired
```mermaid
flowchart TD
  DR["Documentation/README.md"] --> DC["Documentation/compatibility"]
  DR --> KI["Documentation/KnownIssues"]
  RM["releases/README.md"] --> N48["releases/net48"]
  BC["bc-readme-gen/Program.cs"] --> DC
  PJ["data/platforms.json"] --> LP["listes de projets"]
```

## Trying it
No documented command: a purely documentary repository.

## Cost and gotchas
Free. Product issues should be reported in the main repositories, not here.

## What it is not
Neither the .NET runtime nor the SDK.
Not an official support channel.

## Alternatives
Awesome .NET: a community list of libraries, for finding a specific tool.

## For you
Ignore: a .NET documentation index, outside a Python-centred data profile.
