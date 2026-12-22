# SplitScreen-Me/splitscreenme-nucleus

> Windows **application** that simulates split screen by launching several instances of the same game.

## The problem
Many multiplayer games do not offer split screen.
Otherwise, playing together on a single PC requires several machines and copies.

## What it actually does
Creates symbolic links to the game files and opens several instances, each bound to a controller.
Links them over LAN or through multiplayer emulators, then resizes and places the windows.
The README announces more than 800 compatible games, through per-game handlers.

## How it is wired
```mermaid
flowchart TD
  TOOL["Master/NucleusCoopTool"] --> GAMING["Master/NucleusGaming"]
  GAMING --> THIRD["Master/ThirdParty"]
  GAMING --> HOOK["Master/Nucleus.Hook"]
  GAMING --> SHOOK["Master/Nucleus.SHook"]
  SLN["Master/NucleusCoop.sln"] --> TOOL
```

## Trying it
No command documented. Download the latest release and follow the installation guide.

## Cost and gotchas
Free. Requires .NET Framework 4.7.2, the Visual C++ redistributables and sometimes WebView2.
Relies on third-party tools (Steam emulators, Steamless) whose use may conflict with some games' terms.

## What it is not
Does not add multiplayer to a single-player game: you need an online or LAN mode, or a mod.
Windows only.

## Alternatives
None named in the README.

## For you
Skip: it is a Windows gaming tool, with nothing for data or ML.
