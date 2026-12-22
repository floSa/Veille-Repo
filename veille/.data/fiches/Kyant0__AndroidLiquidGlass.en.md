# Kyant0/AndroidLiquidGlass

> Customisable **liquid glass effect** for Compose Multiplatform interfaces.

## The problem
Reproducing a glass effect with blur and refraction requires shaders.

## What it actually does
A drawing modifier that applies effects, lens, highlights and shadows to a background; a catalogue application shows buttons, sliders and tabs.

## How it is wired
```mermaid
flowchart TD
  A["MainContent.kt"] --> EX["destinations"]
  EX --> B["Backdrop.kt"]
  D["DrawBackdropModifier.kt"] --> L["LayerBackdrop.kt"]
  L --> B
  D --> S["BackdropEffectScope.kt"]
  S --> C["RuntimeShaderCache.kt"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. Installation and required versions not described in the README.

## What it is not
Not a component library: the buttons shown are examples to recreate.

## Alternatives
No alternative named in the README.

## For you
Skip: a mobile visual effect, with no data or AI use.
