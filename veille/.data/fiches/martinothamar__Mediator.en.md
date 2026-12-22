# martinothamar/Mediator

> **The .NET mediator pattern generated at compile time**, for performance-conscious C# developers.

## The problem
Reflection-based mediators cost at startup, support Native AOT poorly and fail at runtime.

## What it actually does
A source generator produces the `IMediator` implementation and the DI registration.
Handles requests, commands, notifications, streams and pipeline behaviours.
Flags a missing handler at compile time; emits metrics and traces in OpenTelemetry format, when enabled.

## How it is wired
```mermaid
flowchart TD
  IG["IncrementalMediatorGenerator.cs"] --> CA["CompilationAnalyzer.cs"]
  CA --> MG["MediatorImplementationGenerator.cs"]
  MG --> TPL["Mediator.sbn-cs"]
  TPL --> IM["IMediator.cs"]
  IM --> PUB["TaskWhenAllPublisher.cs"]
  SMP["samples/apps/ASPNET_Core"] --> IM
```

## Trying it
```bash
dotnet add package Mediator.SourceGenerator --version 3.0.*
dotnet add package Mediator.Abstractions --version 3.0.*
```

## Cost and gotchas
.NET SDK required. The generator is installed in a single executable project, otherwise errors; pipeline behaviours are added by hand.

## What it is not
Not a distributed message bus: everything stays in-process. The API resembles MediatR without being a guaranteed replacement.

## Alternatives
- MediatR: the reference library, whose API this one takes up.

## For you
Skip it outside a .NET service: the interest is architectural and specific to C#, not to a data or AI workflow.
