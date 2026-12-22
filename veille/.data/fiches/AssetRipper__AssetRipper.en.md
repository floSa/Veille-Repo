# AssetRipper/AssetRipper

> **Unity game file analyzer, for developers who inspect or convert their assets.**

## The problem
A built game does not tell which useless assets it ships or which references are broken.
Recovering your own assets in Unity format is laborious.

## What it actually does
Loads a game's files (Unity 3.5.0 to 6000.4), rebuilds the serialized objects and exports them.
Outputs models, textures, audio, scripts or a Unity project.
Spots dependencies embedded by mistake and unstripped code.

## How it is wired
```mermaid
flowchart TD
  FS["LocalFileSystem.cs"] --> SR["SchemeReader.cs"]
  SR --> SF["SerializedFile.cs"]
  SF --> COL["AssetCollection.cs"]
  COL --> GB["GameBundle.cs"]
  GB --> EXP["ExportHandler.cs"]
  GB --> PRIM["PrimaryContentExporter.cs"]
  GB --> DEP["DependenceGrapher"]
```

## Trying it
No command documented in the README: download a published release.

## Cost and gotchas
Free; the Premium edition requires a USD 10 subscription.
Quality varies with the Unity version, and extracting assets from a third-party game may violate its rights.

## What it is not
Not a Unity product.
The README does not promise a faithful reconstruction of the original project.

## Alternatives
None cited in the README.

## For you
Skip it: a game development tool, with nothing for data or MLOps apart from building an image set you hold the rights to.
