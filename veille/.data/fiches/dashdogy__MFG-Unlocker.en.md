# dashdogy/MFG-Unlocker

> **Windows DLL** adding DLSS or XeSS multi frame generation to games, for PC gamers.

## The problem
Multi frame generation is restricted to certain cards and certain games, with limited settings.
A gamer with an older card has no access to it.

## What it actually does
A DLL placed next to the game executable unlocks DLSS multipliers (up to 6x, dynamic mode) on RTX 20 to 50.
It adds XeSS MFG on NVIDIA, AMD and Intel (standalone mode experimental) and DLSS 5 in some games.
A menu opens in game with Backspace. On RTX 50, it only adds the controls.

## How it is wired
```mermaid
flowchart TD
  ED["entry_detour.cpp"] --> SM["single_module.cpp"]
  SM --> PAT["patcher.cpp"]
  PAT --> NP["nvidia_mfg_policy.cpp"]
  NP --> D5["dlss5.cpp"]
  SM --> XM["xess/xess_mod.cpp"]
  SM --> OD["overlay_dx12.cpp"]
  SM --> OPT["optiscaler_host.cpp"]
```

## Trying it
No documented command. Download the zip from the Releases, rename `MFGUnlocker.dll` to `version.dll` or `winmm.dll` depending on the game, place it next to the executable, then enable Frame Generation.

## Cost and gotchas
Free. Windows x64 and a compatible card; DLSS MFG requires a Streamline integration already present in the game.
Not supported in games with anti-cheat.

## What it is not
No guarantee of smoothness: the displayed maximum is not necessarily applicable by the active pipeline.
Not an NVIDIA or Intel product.

## Alternatives
- OptiScaler: prefer (or combine) it to handle upscaling and frame generation in a single tool.

## For you
Skip it for a data / AI profile: it is a game mod that brings nothing to training or inference.
