# dotnet/extensions

> **Suite of .NET libraries for production applications, AI included.**

## The problem
Resilience, telemetry, compliance and AI abstractions get rewritten for every service.

## What it actually does
Abstractions and middleware for generative models, document ingestion into chunks.
HTTP resilience built on Polly, ASP.NET diagnostics, redaction of sensitive data.
AI response evaluation with Azure storage, analyzers and testing tools.

## How it is wired
```mermaid
flowchart TD
  APP["Développeur"] --> ING["IngestionPipeline.cs"]
  ING --> RD["Lecteur de documents"]
  ING --> CW["Écriture des chunks"]
  APP --> RES["HTTP resilience"]
  APP --> EV["AzureStorageResultStore.cs"]
  APP --> RT["OpenAIRealtimeClientSession.cs"]
```

## Trying it
No command in the README; it points to the build instructions.

## Cost and gotchas
Free, but the AI services called are billed separately.
Requires the .NET SDK.

## What it is not
Not an application or a model: these are building blocks to compose.

## Alternatives
No alternative named in the README.

## For you
Worth watching for the AI abstractions and evaluation if your organization develops in .NET.
