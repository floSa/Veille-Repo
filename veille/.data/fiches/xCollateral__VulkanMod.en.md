# xCollateral/VulkanMod

> A Fabric mod replacing Minecraft's OpenGL rendering with a Vulkan engine.

## The problem
Minecraft's OpenGL rendering weighs on the CPU and GPU.

## What it actually does
Replaces the rendering engine with a Vulkan engine.
Optimizes terrain, chunk building and entities.
Adds native Wayland support and windowed fullscreen.

## How it is wired
```mermaid
flowchart TD
  G4["gradlew"] --> G3["settings.gradle"]
  G3 --> G1["build.gradle"]
  G2["gradle.properties"] --> G1
  G1 --> S1["src/main"]
  A["assets/vulkanmod"] --> S1
```

## Trying it
No command documented: install Fabric then drop `VulkanMod.jar` into `.minecraft/mods`.

## Cost and gotchas
Free. Vulkan-compatible GPU required (implicit); shaders go through Beryl.

## What it is not
Not a shader pack. No quantified gain is given.

## Alternatives
None named in the README.

## For you
Skip: game graphics optimization, unrelated to AI or data.
