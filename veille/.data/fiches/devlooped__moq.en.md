# devlooped/moq

> **Mocking library** for .NET tests, here in its upcoming version 5.

## The problem
Testing a class that depends on interfaces forces you to hand-write test doubles that are tedious to maintain.

## What it actually does
Creates mocks configurable with `Returns` and `Throws`, checks calls with `Verify`, handles `ref` and `out` and multiple interfaces. Mocks are compiled into the project or created by dynamic proxy. Roslyn analyzers generate typed setups (C# 14 and later).

## How it is wired
```mermaid
flowchart TD
  API["Verify.cs et ReturnsExtension.cs"] --> RT["DefaultMockRuntime.cs"]
  PK["Moq.Package/Mock.cs"] --> RT
  RT --> PIP["MockBehaviorPipeline.cs"]
  CG["CompiledProxy/MockGenerator.cs"] --> RT
  DP["DynamicMockFactory.cs"] --> RT
  SG["MockSetupGenerator.cs"] --> SU["MockSetup.cs"]
```

## Trying it
No installation command in the README, which only gives a CI package feed: `https://pkg.kzu.app/index.json`.

## Cost and gotchas
Free. The real requirement is .NET. The branch holds the upcoming v5; the stable v4.x is on the `v4` branch, with its own source and licence.

## What it is not
It is not the stable version used today. The API shown differs from Moq 4.

## Alternatives
None named in the README.

## For you
Of no interest for Python data work; only if you test C#, and then in v4.
