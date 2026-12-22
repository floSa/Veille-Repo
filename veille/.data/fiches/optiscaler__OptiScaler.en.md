# optiscaler/OptiScaler

> **Windows middleware that replaces the upscaler of DLSS, FSR or XeSS compatible games.**

## The problem
A game imposes its upscalers, not always suited to the player's graphics card.

## What it actually does
An injected DLL that intercepts upscaling calls (DX11, DX12, Vulkan) and redirects them to another engine. Experimental frame generation and a settings overlay.

## How it is wired
```mermaid
flowchart TD
  D["dllmain.cpp"] --> H["hooks"]
  H --> I["inputs"]
  I --> FP["FeatureProvider_Dx12.cpp"]
  FP --> DL["DLSSFeature.cpp"]
  FP --> F["FFXFeature.cpp"]
  FP --> X["XeSSFeature.cpp"]
  C["Config.cpp"] --> FP
```

## Trying it
No documented command: installation is described in the wiki.

## Cost and gotchas
Free. FSR4 is officially limited to RDNA3 and RDNA4 GPUs. The README forbids online use (risk of an anti-cheat ban).

## What it is not
Not a way to add upscaling to games that have none. No official website or manager.

## Alternatives
None as a substitute; dlssg-to-fsr3 is built in.

## For you
Gaming comfort only, unrelated to ML work.
