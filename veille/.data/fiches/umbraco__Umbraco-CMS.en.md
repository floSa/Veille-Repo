# umbraco/Umbraco-CMS

> **Content management system** in .NET, for teams that publish websites.

## The problem
Letting non-developers edit a site requires a dedicated administration tool.

## What it actually does
Editors manage content through an administration interface and a management API.
Published content is served by a delivery API, with preview and search.
Extensible in .NET.

## How it is wired
```mermaid
flowchart TD
  client["Client d'API"] --> deliv["Api.Delivery Controllers"]
  client --> mgmt["Api.Management Controllers"]
  deliv --> cache["PublishedCache.HybridCache"]
  mgmt --> core["Umbraco.Core Models"]
  mgmt --> search["Infrastructure Search"]
```

## Trying it
```bash
dotnet new install Umbraco.Templates
dotnet new umbraco --name MyProject
cd MyProject
dotnet run
```

## Cost and gotchas
MIT and free; you need the .NET SDK and runtime, plus hosting.

## What it is not
The README advises against running Umbraco from this source code: install the templates, then extend.
It is not a static site generator.

## Alternatives
None named in the README.

## For you
Skip: a .NET web CMS, unrelated to data or MLOps.
