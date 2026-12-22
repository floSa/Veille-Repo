# mob-sakai/SoftMaskForUGUI

> **Unity component for soft-edged masking in uGUI interfaces.**

## The problem
The standard mask of a Unity interface cuts with hard edges.
Fades require a specific shader.

## What it actually does
The mask shape is rendered into a temporary texture.
The masked elements receive a material whose shader reads this texture.
Inspectors and a migration tool are provided.

## How it is wired
```mermaid
flowchart TD
  sm["SoftMask.cs"] --> rt["RenderTextureRepository.cs"]
  smb["SoftMaskable.cs"] --> mat["MaterialRepository.cs"]
  rt --> s1["SoftMask.shader"]
  mat --> s2["SoftMaskable.shader"]
  s2 --> cg["SoftMask.cginc"]
  ed["SoftMaskEditor.cs"] --> sm
```

## Trying it
No documented command.

## Cost and gotchas
You need Unity; the root README only points to `Packages/src/README.md`.
Compatible versions are not documented here.

## What it is not
It is not a tool outside Unity.
It is not a UI engine.

## Alternatives
No alternative named in the README.

## For you
Ignore: a Unity graphics effect, unrelated to data or ML.
