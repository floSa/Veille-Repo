# dotnet/macios

> **.NET SDK for building native applications on Apple platforms in C#.**

## The problem
Writing native Apple code requires Objective-C or Swift.
.NET teams want to stay in C#.

## What it actually does
It exposes Apple APIs in C#, with partly generated bindings.
It provides the native runtime, the MSBuild tasks and the linker.
It covers iOS, Mac Catalyst, macOS and tvOS, on its own or with .NET MAUI.

## How it is wired
```mermaid
flowchart TD
  rgen["src/rgen"] --> src["src (Foundation, UIKit)"]
  src --> rt["runtime"]
  dn["dotnet"] --> ms["msbuild"]
  ms --> tools["tools"]
  tools --> rt
  tests["tests"] --> src
```

## Trying it
```bash
dotnet workload install ios macos tvos maccatalyst
```

## Cost and gotchas
Free; the .NET CLI is required, other prerequisites are not detailed in the README.
GitHub did not identify the license.

## What it is not
It is not a cross-platform UI framework: that is the role of .NET MAUI.
The old Xamarin.iOS and Mac are abandoned.

## Alternatives
No alternative named in the README.

## For you
Skip it for a data / AI profile: tooling for Apple application development in C#, outside your scope.
