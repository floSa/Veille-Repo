# Escartem/AnimeStudio

> **Unity asset extractor** with a GUI and command line, for modders.

## The problem
The bundles of some Unity games are encrypted, and generic tools cannot read them.

## What it actually does
Opens bundles, previews and exports textures, meshes, animations, audio and shaders.
Handles dozens of games with their own decryption.
Maps an entire installation and compares two versions.

## How it is wired
```mermaid
flowchart TD
  GUI["AnimeStudio.GUI"] --> CORE["AnimeStudio lecture"]
  CLI["AnimeStudio.CLI"] --> CORE
  CORE --> UTIL["AnimeStudio.Utility"]
  CORE --> PINV["AnimeStudio.PInvoke"]
  PINV --> LIBS["AnimeStudio.Libraries DLL"]
  UTIL --> FBX["AnimeStudio.FBXWrapper"]
```

## Trying it
```bash
AnimeStudio.CLI.exe <input> <output> --game GI --types Texture2D,Sprite --export_type convert
```

## Cost and gotchas
Windows x64 with the .NET Desktop runtime. FMOD is limited to non-commercial use.
Choosing the wrong game makes loading fail.

## What it is not
It is not permission to reuse the extracted assets, which remain the publishers'.

## Alternatives
None cited as a replacement; the project descends from Razmoth's Studio and Perfare's AssetStudio.

## For you
Skip it, as extracting assets from encrypted games raises rights issues and serves no data need.
