# dotnet/AspNetCore.Docs

> **Sources of the official ASP.NET Core documentation, published on Microsoft Learn.**

## The problem
Developing with ASP.NET Core without an up-to-date, correctable reference slows work down.

## What it actually does
Markdown articles organized by topic in `aspnetcore/`, published with docfx, with style, spelling and link checks.

## How it is wired
```mermaid
flowchart TD
  IDX["aspnetcore/index.yml"] --> FUND["fundamentals"]
  IDX --> TUT["tutorials"]
  DFX["docfx.json"] --> IDX
  OPS[".openpublishing.publish.config.json"] --> DFX
  MDL[".markdownlint.json"] --> FUND
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, under CC-BY-4.0. Problems are reported through the form at the bottom of each article.

## What it is not
Not the ASP.NET Core code nor the 4.x documentation.

## Alternatives
- dotnet/AspNetDocs: ASP.NET 4.x documentation.

## For you
Off topic for a Python and ML profile, unless there is a .NET service to integrate.
