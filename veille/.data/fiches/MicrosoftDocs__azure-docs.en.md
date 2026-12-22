# MicrosoftDocs/azure-docs

> **Public sources of the Azure documentation**, for readers and contributors.

## The problem
Reporting or fixing an error in a cloud's documentation requires access to its sources.

## What it actually does
Hosts articles on Azure products: identity, API Management, App Service, Analysis Services.
Accepts contributions according to a dedicated guide.
No application code.

## How it is wired
Simplified diagram based on the sheet, with no diagram provided.
```mermaid
flowchart TD
  reader["Lecteur"] --> corpus["articles/"]
  corpus --> api["api-management"]
  corpus --> app["app-service"]
  corpus --> b2c["active-directory-b2c"]
  contrib["Contributeur"] --> corpus
```

## Trying it
No documented command.

## Cost and gotchas
Free, CC-BY-4.0. Contributing requires a GitHub account and editing tools. 1,803 open issues.

## What it is not
Not an SDK nor runnable examples.
Reading is more convenient on the documentation site than in the repository.

## Alternatives
None mentioned in the README.

## For you
Skip it as a repository to follow; it is only useful if you need to index the Azure documentation in a RAG, with attribution.
