# xland/ScreenCapture

> Small screenshot tool for Windows: annotation, scrolling capture, recording, OCR, QR.

## The problem
A lightweight, install-free capture tool that annotates, records and reads text is missing.

## What it actually does
Capture, annotations (shapes, arrows, mosaic, text), scrolling capture, GIF and MP4 recording, OCR via a separate plugin, QR code reading, color picker with RGB, HEX, CMYK copy. A single executable, launched with command-line arguments, portable mode.

## How it is wired
```mermaid
flowchart TD
  A["Src/main.cpp"] --> B["Src/App.cpp"]
  B --> C["Src/Tray.cpp"]
  B --> E["Src/Lang.cpp"]
  I["Src/Win/WinCap.cpp"] --> F["Src/Tool/ToolMain.cpp"]
  I --> J["Src/Win/CapVideo.cpp"]
  I --> L["Src/quirc/quirc.c"]
  C --> I
```

## Trying it
```bash
ScreenCapture.exe --auto-quit=true
ScreenCapture.exe --enter=long
ScreenCapture.exe --enter=ocr
```

## Cost and gotchas
Free, MIT. Windows 10 1803 or newer. OCR requires downloading `ImageReader.exe` separately (about 25 MB). Built with Visual Studio 2026. README written mostly in Chinese.

## What it is not
Not a cross-platform application. No cloud or sharing built in according to the README.

## Alternatives
No alternative named in the README.

## For you
Ignore: Windows screenshot utility, unrelated to data / AI / MLOps work.
