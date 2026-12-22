# dotnetcore/BootstrapBlazor

> **Blazor UI components** based on Bootstrap, for .NET developers of enterprise applications.

## The problem
Blazor alone forces you to rewrite tables, forms and buttons for every application.

## What it actually does
Provides Razor components with localization through JSON files, a demo site, unit tests and a command-line project template.

## How it is wired
```mermaid
flowchart TD
  P["Version.props"] --> B["src/BootstrapBlazor"]
  L["localization json"] --> B
  B --> S["src/BootstrapBlazor.Server"]
  U["test/UnitTest"] --> B
  SC["scripts/llms"] --> S
```

## Trying it
```bash
dotnet add package BootstrapBlazor
dotnet new install Bootstrap.Blazor.Templates::*
dotnet new bbapp
```

## Cost and gotchas
.NET SDK required. You have to declare the root component, the stylesheet, the script and the service.

## What it is not
Not usable outside Blazor. It is not a complete application framework.

## Alternatives
No alternative named in the README.

## For you
Skip it unless your UI is in .NET: in Python data work, it does not fit in.
