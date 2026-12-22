# roflmuffin/CounterStrikeSharp

> Server-side **C# modding framework** for writing Counter-Strike 2 plugins.

## The problem
Writing CS2 server plugins at the native level gives code that is hard to test and maintain.

## What it actually does
A C++ Metamod plugin loads a .NET 8 runtime and exposes the engine functions to C#.
Console and chat commands, game events, timers, listeners.
Access to player values through the schema system.

## How it is wired
```mermaid
flowchart TD
  MM["src/mm_plugin.cpp"] --> CORE["src/core/"]
  CORE --> SCR["src/scripting/ natives"]
  SCR --> LIBS["libraries/dotnet/ hostfxr"]
  LIBS --> API["CounterStrikeSharp.API"]
  API --> EX["examples/"]
```

## Trying it
```bash
git clone https://github.com/roflmuffin/counterstrikesharp
git submodule update --init --recursive
mkdir build
cd build
cmake ..
cmake --build . --config Debug
```

## Cost and gotchas
You need a CS2 server with Metamod Source, and CMake to compile.
GPLv3 license with an exemption for published plugins, to be read in LICENSE.

## What it is not
It is not a client-side cheat.
Some features, such as fake console variables, are not fully reverse engineered.

## Alternatives
None cited as a replacement; the README credits SourceMod and Source.Python as inspirations.

## For you
Skip it, as it is game server modding unrelated to data or MLOps.
