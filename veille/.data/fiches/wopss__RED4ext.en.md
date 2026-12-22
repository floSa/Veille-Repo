# wopss/RED4ext

> **A script extender for the Cyberpunk 2077 engine, intended for modders.**

## The problem
The REDengine 4 engine does not expose everything a mod wants to change.
Otherwise each mod would have to handle its own injections.

## What it actually does
A loader poses as `winmm.dll` and loads the main DLL into the game.
That DLL sets Detours hooks, manages plugins and the compilation of Redscript scripts.
The SDK of reverse-engineered types is in a separate repository.

## How it is wired
```mermaid
flowchart TD
  WIN["Proxies/winmm.cpp"] --> LM["loader/Main.cpp"]
  LM --> APP["dll/App.cpp"]
  APP --> ST["States"]
  ST --> SYS["Hooking et Plugin"]
  SYS --> H2["LoadScripts.cpp"]
  H2 --> SCS["ScriptCompilerSettings.cpp"]
```

## Trying it
No command in the README; see the installation instructions and `BUILDING.md`.

## Cost and gotchas
You must own Cyberpunk 2077.
A game update can break the hooks, and third-party plugins run with the game's privileges.

## What it is not
Not a mod in itself: it changes nothing without plugins.

## Alternatives
None named in the README; Script Hook V is cited as an equivalent for another game.

## For you
Skip: game modding, unrelated to your topics.
