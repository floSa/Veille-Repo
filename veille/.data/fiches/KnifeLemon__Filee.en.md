# KnifeLemon/Filee

> Local file converter, triggered by dragging and dropping onto a circular menu near the cursor.

## The problem
Converting a file means opening an online site (and uploading your data) or an office suite.

## What it actually does
Hold a key, drag files and drop them onto a format. About 270 formats: images, PDF, Word, Excel, HWP, e-books, archives, fonts, CAD, 3D, geospatial. Most work without Office; some need an optional engine (Ghostscript, LibreOffice, Pandoc, calibre, FFmpeg) downloaded on demand. `filee` command, watched folders, presets. Nothing is sent online.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  DRAG["Glisser des fichiers"] --> DONUT["Menu circulaire"]
  DONUT --> CORE["Convertisseurs intégrés"]
  CORE --> ENG["Moteurs optionnels"]
  CORE --> OUT["Fichier à côté de l'original"]
  CLI["Commande filee"] --> CORE
```

## Trying it
```powershell
winget install KnifeLemon.Filee
```
```bash
filee convert photo.heic --to jpg
filee convert *.png --to webp --quality 80 -o converted
filee watch D:\Inbox --to pdf --move-originals
```

## Cost and gotchas
Free. On Linux, drag gestures require X11. The macOS package is not notarized. Network connections are limited: update check, engines, preset gallery. Build with .NET 10 if needed.

## What it is not
Neither an online service nor an editor: it converts, without modifying the content. The Sign PDF button places a signature image, not a certificate-based digital signature.

## Alternatives
No alternative named in the README.

## For you
Worth watching: handy for converting varied formats without sending data; no direct link to your AI work, so keep it for convenience.
