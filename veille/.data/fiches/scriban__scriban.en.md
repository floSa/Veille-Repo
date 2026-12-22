# scriban/scriban

> Templating and scripting engine for .NET, compatible with Liquid syntax.

## The problem
Generating text in .NET by concatenation quickly becomes unreadable. Letting users write templates also requires controlling what they can call.

## What it actually does
It parses a template into a syntax tree, then evaluates it against .NET objects exposed by the host. It reads Scriban or Liquid syntax and can convert the latter into the former. Sandboxed execution limits objects, strings and output. Async rendering and AOT compilation are supported.

## How it is wired
```mermaid
flowchart TD
  G["src/Scriban.AsyncCodeGen"] --> L["src/Scriban"]
  B["src/Scriban.Benchmarks"] --> L
  A["src/Scriban.AppService"] --> L
  T["src/Scriban.Tests"] --> L
  S["site/docs"] -.-> L
```

## Trying it
```bash
dotnet add package Scriban
```

## Cost and gotchas
Free; requires a runtime compatible with .NET 6 or .NET Framework 4.7.2. .NET members are exposed in lowercase with `_`, unless `MemberRenamer` is configured.

## What it is not
It is not an exact Liquid engine: compatibility has restrictions. It cannot be used outside .NET.

## Alternatives
- Fluid: a Liquid engine for .NET, if only Liquid syntax matters.
- dotliquid: a .NET port of Liquid.
- Handlebars.Net: if your templates are already in Handlebars.

## For you
Skip unless you have a .NET project: in Python, the templating need is covered without leaving your stack.
