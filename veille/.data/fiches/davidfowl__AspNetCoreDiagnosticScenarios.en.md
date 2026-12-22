# davidfowl/AspNetCoreDiagnosticScenarios

> **Catalogue of ASP.NET Core anti-patterns with runnable controllers and fix guides.**

## The problem
Mistakes like `async void` or misuse of `HttpClient` pass the tests and break under load. They are hard to recognise without an example.

## What it actually does
Gathers problems encountered with customers, on GitHub and Stack Overflow. The controllers in `Scenarios` reproduce each case (memory leak, fire-and-forget task, `HttpClient`) and the Markdown guides explain the fix, notably on asynchronous programming.

## How it is wired
```mermaid
flowchart TD
  prg["Program.cs"] --> stp["Startup.cs"]
  stp --> av["AsyncVoidController.cs"]
  stp --> hcc["HttpClientController.cs"]
  stp --> ml["MemoryLeakController.cs"]
  ag["AsyncGuidance.md"] --> av
  hg["HttpClientGuidance.md"] --> hcc
```

## Trying it
No command documented in the README: read the linked guides.

## Cost and gotchas
Free to read, but no licence declared: reuse of the code is not allowed by default. Last push in May 2024, some advice may be dated.

## What it is not
Not a library nor an automatic analyser. Nothing to integrate into a project.

## Alternatives
No alternative named in the README.

## For you
Skip it outside a .NET project: the async lessons are specific to ASP.NET Core and do not apply to a Python stack.
