# dotnet/dotnet-api-docs

> **Source** of the API reference for .NET 8 and later, for developers and contributors.

## The problem
The reference of a large platform has to be corrected and completed continuously.

## What it actually does
Contains the XML text and code snippets the reference is built from, with examples coming from dotnet/samples.
For some assemblies, documentation is fixed in their source code and ported here.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart TD
  SRC["Commentaires du code source"] --> XML["XML de ce dépôt"]
  SNIP["Extraits de code"] --> XML
  SAMP["dotnet/samples"] --> SITE["Référence publiée"]
  XML --> SITE
  ISS["Issues GitHub"] --> XML
```

## Trying it
No command documented.

## Cost and gotchas
Free. More than 1,600 open issues; some pages cannot be edited here.

## What it is not
Not the conceptual documentation (dotnet/docs) nor the .NET Framework one.

## Alternatives
- dotnet/dotnetfw-api-docs: .NET Framework reference.
- dotnet/docs: conceptual guides.

## For you
Skip it: without .NET development, the published online reference is enough.
