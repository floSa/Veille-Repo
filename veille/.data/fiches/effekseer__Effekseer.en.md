# effekseer/Effekseer

> **Particle effect editor** for games, with runtimes to integrate.

## The problem
Creating visual effects by hand forces programmers to do the artists' work.

## What it actually does
An editor lets you design effects, which runtimes replay inside the application.
Targets DirectX, Metal, Vulkan, OpenGL and WebGL.
Plugins exist for Unity, Godot, Unreal and Cocos2d-x.

## How it is wired
```mermaid
flowchart TD
  L["EffekseerLauncher"] --> ED["Dev/Editor"]
  FBX["fbxToEffekseerModelConverter"] --> ED
  ED -->|"effets exportés"| CPP["Dev/Cpp runtimes"]
  CM["Dev/CMakeLists.txt"] --> CPP
  EX["Examples/"] --> CPP
```

## Trying it
No command documented. Building is described in the HowToBuild document.

## Cost and gotchas
Free under MIT. The `master` branch is under development: do not use it in production.

## What it is not
It is not a game engine or a data visualization tool.

## Alternatives
None named in the README.

## For you
Skip it, as game particle effects have no place in data or AI work.
