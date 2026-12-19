# Zaneris/passenger

> Free IDE for C# and .NET with built-in reverse debugging, profiling and Hot Reload.

## The problem
An advanced debugger, a profiler and database tools usually live in paid IDEs or extensions.

## What it actually does
IDE built on .NET 11: a debugger that records every call (step backwards), Hot Reload, CPU and memory profiling, DB Deck for many databases, container and Aspire debugging, Godot 4 support, XAML designers. An agent (Claude Code, Codex, Copilot) can drive it over MCP.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Éditeur C# (Roslyn)"] --> B["Débogueur (ICorDebug)"]
  A --> C["Profileur (EventPipe)"]
  A --> D["DB Deck"]
  A --> E["Serveur MCP --mcp-attach"]
  E --> F["Agent de code"]
```

## Trying it
```bash
brew install passenger-ide
winget install PassengerIDE.Passenger
passenger-ide . --file Program.cs --caret 12:5
```

## Cost and gotchas
Free, MIT, no telemetry announced. A .NET 8+ SDK is required for your projects, Git too, Node for web. Repository created in October 2026 with 168 open issues. Translations are machine-made. The README provided was truncated.

## What it is not
Neither .NET Framework nor Mono. The Windows Forms designer only works on Windows.

## Alternatives
Visual Studio and Rider are mentioned in the README (shortcuts, paid tools).

## For you
Ignore: a .NET IDE does not serve your daily data/AI work unless you write C#; its youth calls for caution.
