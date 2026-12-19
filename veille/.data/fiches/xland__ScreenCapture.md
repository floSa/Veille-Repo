---
schema: 1
depot: xland/ScreenCapture
source_readme_sha: fc1949f65d8579d8
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# xland/ScreenCapture

> Petit outil de capture d'écran pour Windows : annotation, capture défilante, enregistrement, OCR, QR.

## Le problème
Il manque un outil de capture léger, sans installation, qui annote, enregistre et lit le texte.

## Ce que ça fait vraiment
Capture, annotations (formes, flèches, mosaïque, texte), capture défilante, enregistrement GIF et MP4, OCR via un plugin séparé, lecture de QR codes, pipette de couleur avec copie RGB, HEX, CMYK. Un seul exécutable, lancement par arguments de ligne de commande, mode portable.

## Comment c'est branché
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

## Essayer
```bash
ScreenCapture.exe --auto-quit=true
ScreenCapture.exe --enter=long
ScreenCapture.exe --enter=ocr
```

## Coût et pièges
Gratuit, MIT. Windows 10 1803 ou plus récent. L'OCR demande de télécharger séparément `ImageReader.exe` (environ 25 Mo). Compilation avec Visual Studio 2026. README rédigé surtout en chinois.

## Ce que ce n'est pas
Pas une application multiplateforme. Aucun cloud ni partage intégré dans le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire Windows de capture d'écran, sans lien avec le travail data / IA / MLOps.

