# Tencent/puerts

> **Multi-language scripting** for Unity, Unreal and .NET, with bridges to C# and C++.

## The problem
Iterating on game logic in C++ or C# forces recompilation and shuts off access to scripting ecosystems.

## What it actually does
Runs TypeScript, Lua or Python in Unity (only JavaScript and TypeScript under Unreal), with a common `ScriptEnv` API and generated type declarations. Puerts.AI adds an editor assistant and an MCP server built into Unity.

## How it is wired
```mermaid
flowchart TD
  UN["unity/native"] --> UP["unity/upms"]
  UA["unity/agent_proj"] --> UP
  NUG["unity/nuget"] --> UN
  PL["unreal/Puerts"] --> TP["unreal/TestProject"]
  DOC["doc"] --> UP
  DOC --> PL
```

## Trying it
No shell command: the README shows C# (`new ScriptEnv(new BackendPython())`) and points to the installation guides.

## Cost and gotchas
Free. You need a game engine. The Python backend is limited to desktop, QuickJS has no debugging. A language model for the assistant is not supplied (cost not documented).

## What it is not
It is not a game engine nor a general-purpose Python bridge for data.

## Alternatives
None named in the README.

## For you
Only the single-tool MCP server is a design idea worth noting for your agents; the rest is about games.
