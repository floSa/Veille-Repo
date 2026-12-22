# ppy/osu-framework

> C# **game engine** designed for osu!, aimed at .NET game developers.

## The problem
A minimal engine leaves you to rewrite the basic UI, text rendering, advanced input and performance measurement tools.

## What it actually does
Provides graphics, input, audio and a platform layer, with UI elements, font and texture loading and performance overlays. Projects adapt the core to iOS, Android and native libraries. Visual tests let you develop components in isolation.

## How it is wired
```mermaid
flowchart TD
  A["Game.cs"] --> B["Graphics"]
  A --> C["Input"]
  A --> D["Audio"]
  A --> E["Platform"]
  E --> F["osu.Framework.Android"]
  G["SourceGeneration"] --> B
  H["Tests/Visual"] --> A
```

## Trying it
The README only gives code analysis; building goes through the IDE.
```bash
powershell ./InspectCode.ps1
InspectCode.sh
```

## Cost and gotchas
.NET 10 SDK required, and `ffmpeg` installed on the system under Linux for video. Visual Studio, Rider or VS Code recommended.

## What it is not
Not the osu! game itself, and not a general-purpose engine with a graphical editor. The README mainly describes work on the framework; its usage is left to the wiki and the project templates.

## Alternatives
None cited in the README.

## For you
Skip it: it is a C# game engine, far from data and MLOps.
