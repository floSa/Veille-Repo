# unoplatform/Uno.Wasm.Bootstrap

> **A package that runs .NET assemblies in WebAssembly in the browser.**

## The problem
Running .NET in a browser requires compiling, linking and booting the runtime.

## What it actually does
MSBuild tasks prepare the resources and `index.html`, then a TypeScript bootstrapper loads the runtime. Only console output is provided. Documented options: threads, PWA, profiling, obfuscation.

## How it is wired
```mermaid
flowchart TD
  ST["ShellTask.cs"] --> GN["GenerateUnoNativeAssetsTask.cs"]
  GN --> IH["IndexHtmlHelper.cs"]
  IH --> PW["PwaManifestHelper.cs"]
  GN --> EP["ts/Entrypoint.ts"]
  EP --> BS["Bootstrapper.ts"]
  GN --> WC["Uno.Wasm.WebCIL"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Based on the .NET 9 WebAssembly SDK. Free; the license is not identified by GitHub.

## What it is not
Provides no user interface: you need Uno Platform for that. It is not a standalone web framework.

## Alternatives
- praeclarum (OOui Wasm): work this package takes inspiration from.

## For you
Skip: .NET front-end ecosystem, far from a Python data stack.
