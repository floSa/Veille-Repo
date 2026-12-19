# robbietilton/Compositor

> Free Photoshop-style layered image editor for macOS, for compositing and retouching.

## The problem
Photoshop is expensive and GIMP does not give the creator the same landmarks.

## What it actually does
Layers, folders, masks, adjustment and filter layers, effects, selections, brushes, clone stamp, Camera Raw, PSD and RAW import, PNG/JPEG/WebP/PDF export, Photoshop-style shortcuts. An MCP server (enabled in the settings) lets Claude or ChatGPT drive it. A `.comp` project is a folder of PNG layers and a manifest.

## How it is wired
```mermaid
flowchart TD
  APP["CompositorApp.swift"] --> CV["ContentView.swift"]
  CV --> LP["LayersPanel.swift"]
  LP --> ES["EditorSession.swift"]
  ES --> LR["LayerRenderer.swift"]
  LR --> GC["GPUCanvas.swift"]
  MCP["CompositorMCP/main.swift"] --> ES
```

## Trying it
```bash
brew install --cask robbietilton-compositor
```
Or open `Compositor.xcodeproj` and run the Compositor scheme.

## Cost and gotchas
Free, MIT. macOS 26 minimum, Apple silicon Mac; Xcode 26 to build. English only. PSD import in 8-bit RGB, no CMYK. The Windows and Linux ports are unofficial.

## What it is not
Not officially cross-platform: macOS only. Not a full Photoshop replacement (no CMYK, PSD vectors and vertical text are flattened).

## Alternatives
CompositorWindows, Composa and CompositorLX: unofficial ports for Windows and Linux.

## For you
Watch: useful only if you are on an Apple silicon Mac and want to drive an editor through MCP; single maintainer.
