# dotnet/msbuild

> **.NET build engine**, driven by XML project files, with or without Visual Studio.

## The problem
Building .NET solutions on a CI machine without an IDE requires a standalone engine.

## What it actually does
Reads project files, runs built-in or custom tasks and logs through loggers. An API lets you drive the engine programmatically.

## How it is wired
```mermaid
flowchart TD
  bs["build.sh / build.cmd"] --> eng["eng/"]
  az["azure-pipelines/"] --> eng
  eng --> tasks["src/Tasks"]
  tasks --> fw["src/Framework"]
  ut["src/Tasks.UnitTests"] --> tasks
```

## Trying it
```bash
git clone https://github.com/dotnet/msbuild
.\build.cmd
```

## Cost and gotchas
Free. Building the repository requires Visual Studio 2026 and .NET Framework 3.5 on Windows; the local version may fail for C++.

## What it is not
You do not need to build it to use it: this repository is for contributors. In practice it is not a build tool outside the .NET ecosystem.

## Alternatives
None named in the README.

## For you
Skip it: it concerns .NET tooling, not data or AI.
