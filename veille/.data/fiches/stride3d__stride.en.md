# stride3d/stride

> **C# game engine with a visual editor, geared to realistic rendering and virtual reality.**

## The problem
Developing a game or 3D application in C# requires an engine, a content editor and a rendering pipeline.

## What it actually does
Provides a modular engine and the Game Studio editor.
A CLI installs engine versions, creates projects from templates and opens the editor.
Rendering handles virtual reality; the templates are also available via `dotnet new`.

## How it is wired
```mermaid
flowchart TD
  user(("Créateur")) --> cli["Stride CLI Program.cs"]
  user --> studio["Game Studio"]
  cli --> versions["SDK manager"]
  studio --> preview["Asset previews"]
  preview --> host["GameEngineHost.cs"]
  profiling["QueryManager.cs"] --> device["GraphicsDevice.cs"]
```

## Trying it
```bash
dotnet tool install -g Stride.Cli
stride sdk install
stride new fps -n MyShooter
cd MyShooter && dotnet run --project MyShooter.Windows
stride studio
```

## Cost and gotchas
Free under MIT, backed by the .NET Foundation.
Building from source requires Visual Studio 2026 with the .NET and C++ workloads, plus Git LFS.

## What it is not
This README mainly targets contributors; getting started on making a game is on the website.
Not an engine scripted in Python.

## Alternatives
No alternative named in the README.

## For you
Skip for data or MLOps: unless you need 3D simulation in C#, the ecosystem does not intersect with your tools.
