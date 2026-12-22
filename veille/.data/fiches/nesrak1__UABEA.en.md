# nesrak1/UABEA

> **Editor** for Unity bundles and serialized files, for modding and research.

## The problem
The assets of a Unity game are locked in binary formats that are hard to read and modify.

## What it actually does
Reads and writes Asset Bundles and serialized files, on Windows and Linux.
Plugins handle textures, audio, fonts and text.
A UABEANext version, with dockable windows and multiple bundles, is in progress.

## How it is wired
```mermaid
flowchart TD
  PRG["Program.cs"] --> MW["MainWindow.axaml.cs"]
  MW --> WS["AssetWorkspace.cs"]
  WS --> LIB["AssetsTools.NET.dll"]
  MW --> PM["PluginManager.cs"]
  PM --> TP["TexturePlugin"]
  TP --> TTW["textoolwrap.cpp"]
  PM --> TA["TextAssetPlugin"]
```

## Trying it
No command documented; download a nightly build or the latest release from the README links.

## Cost and gotchas
Free, MIT. For Addressables bundles, you have to neutralise the CRC checks with the indicated tool and replace `catalog.json`.
Respect the terms of use of the modified games.

## What it is not
Not primarily an extractor: the author points to other tools for that.
Not a game engine or editor.

## Alternatives
- nesrak1/UABEANext: the new version, still under construction.
- AssetRipper: for only extracting assets.
- AssetStudio: likewise, for extraction.

## For you
Skip it: a Unity modding tool, of no data / AI interest except for extracting an asset dataset.
