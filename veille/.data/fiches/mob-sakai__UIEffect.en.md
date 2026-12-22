# mob-sakai/UIEffect

> **Unity package of visual effects for interfaces, aimed at game developers.**

## The problem
Adding effects to a Unity interface requires writing your own shaders and scripts.

## What it actually does
The root README only points to `Packages/src/README.md`.
Based on the code: runtime components, editor extensions, shaders and presets.
Demo scenes and tests come with the package.

## How it is wired
```mermaid
flowchart TD
  ED["Editor"] --> RTE["Runtime"]
  RTE --> SH["Shaders"]
  RTE --> PS["UIEffectPresets"]
  RTE --> UT["Utilities"]
  DM["Assets/Demos"] --> RTE
  TS["Assets/Tests"] --> RTE
```

## Trying it
No documented command in the provided README.

## Cost and gotchas
Free under MIT; you need Unity.

## What it is not
Not a standalone tool: it only makes sense within a Unity project.
Installation and usage are not documented in the material provided.

## Alternatives
No alternative named in the README.

## For you
Ignore: Unity graphics effects, unrelated to data or AI work.
