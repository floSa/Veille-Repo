# jakubkozera/vsc-csharp-dev-tools

> VS Code extension for C# developers: solution explorer, NuGet, tests, templates.

## The problem
In VS Code, .NET work remains scattered between CLI commands and separate extensions.

## What it actually does
.sln solution explorer, NuGet manager, test integration (MSTest, xUnit, NUnit), file generation from templates, detection of unused symbols, inline debug values, Entity Framework migration dialog, bookmarks. The repository also describes an AI agents / MCP side. The part of the code provided here is only the Astro documentation site.

## How it is wired
```mermaid
flowchart TD
  A["package.json"] --> B["astro.config.mjs"]
  B --> C["src/components/AskAssistant.tsx"]
  B --> D["src/components/FeedbackForm.tsx"]
  E["src/content.config.ts"] --> F["src/content/docs/solution-explorer"]
  E --> G["src/content/docs/testing-integration"]
```

## Trying it
No documented command. Prerequisites: VS Code 1.100.0 or later and a workspace containing a .sln solution.

## Cost and gotchas
Free. Installation is not described in this README. License not identified by GitHub: read it before any use in a company.

## What it is not
Not a full IDE: it adds features to VS Code. The README excerpts are mostly section outlines, with few verifiable details.

## Alternatives
No alternative named in the README.

## For you
Ignore: C# / .NET tooling unrelated to the data / AI / MLOps profile, and a license to clarify.
