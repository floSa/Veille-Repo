# Sonder9999/better-petit-planet

> Windows desktop toolbox for the game Petit Planet: auto-pickup, fishing, music.

## The problem
Picking up items, fishing, catching insects and playing instruments are repetitive in this game.

## What it actually does
A .NET 8 and WPF application. It captures the screen, reads text with PP-OCRv3 through ONNX Runtime and DirectML, then simulates key presses. YOLO11 models (fishing, trees, flowers) are in beta. It plays music from JSON or MIDI files, with a floating score. Installer with incremental updates (5 MB patch).

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart TD
  A["Capture d'écran Windows"] --> B["OCR PP-OCRv3 DirectML"]
  A --> C["YOLO11 ONNX"]
  B --> D["AutoPick"]
  C --> E["Pêche, arbres, fleurs"]
  D --> F["Simulation clavier souris"]
```

## Trying it
```powershell
powershell -ExecutionPolicy Bypass -File .\setup_dev_assets.ps1 -UseMirror
```

## Cost and gotchas
Free. Run as administrator, game in the foreground, mostly tested at 2K. Models and scores must be downloaded from the releases to build. Account risk, says the README.

## What it is not
Not a general vision tool: everything is tied to a single game. Many features are in beta.

## Alternatives
- BetterGI: source of inspiration for the interface and the triggers.

## For you
Ignore: an example of local vision plus OCR on GPU, but tied to one game and to Windows.
