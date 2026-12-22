# LorisYounger/VPet

> **An animated desktop pet** for Windows, embeddable in any WPF application.

## The problem
Adding an interactive character to Windows software requires animations, state logic and a mod system.
This foundation avoids rewriting it all.

## What it actually does
The application hosts the `VPet-Simulator.Core` core, with interactions, food and jobs.
Loads mods and plugins (`mod/0000_core` folder), distributed through the Steam Workshop.
A ChatGPT setting and a multiplayer mode are present.

## How it is wired
```mermaid
flowchart TD
  mw["MainWindow.xaml.cs"] --> gc["Core/Handle/GameCore.cs"]
  gc --> pl["Core/Handle/PetLoader.cs"]
  pl --> gr["Core/Graph/GraphCore.cs"]
  mw --> cm["Function/CoreMOD.cs"]
  cm --> mod["mod/0000_core/info.lps"]
  mw --> uph["Function/UnifiedPluginHost.cs"]
```

## Trying it
No command: open `VPet.sln` in Visual Studio, build as `x64`, then run `mklink.bat` as administrator.
The playable version is free on Steam.

## Cost and gotchas
Code under Apache-2.0, but the animations have their own licence: attribution mandatory, sale forbidden, contact required for commercial use.
The Zip image bank is forbidden for commercial use.

## What it is not
It is not an AI assistant.
It is not cross-platform: WPF, hence Windows.

## Alternatives
No alternative named in the README.

## For you
Skip: desktop entertainment in C#, with nothing for a data or MLOps profile.
