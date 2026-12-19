---
schema: 1
depot: robbietilton/Compositor
source_readme_sha: 2ec6e3e643b03797
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# robbietilton/Compositor

> Éditeur d'images macOS à calques façon Photoshop, gratuit, pour le compositing et la retouche.

## Le problème
Photoshop coûte cher et GIMP ne donne pas les mêmes repères au créateur.

## Ce que ça fait vraiment
Calques, dossiers, masques, calques de réglage et de filtre, effets, sélections, pinceaux, tampon de duplication, Camera Raw, import PSD et RAW, export PNG/JPEG/WebP/PDF, raccourcis à la Photoshop. Un serveur MCP (activé dans les réglages) permet à Claude ou ChatGPT de le piloter. Un projet `.comp` est un dossier de calques PNG et d'un manifeste.

## Comment c'est branché
```mermaid
flowchart TD
  APP["CompositorApp.swift"] --> CV["ContentView.swift"]
  CV --> LP["LayersPanel.swift"]
  LP --> ES["EditorSession.swift"]
  ES --> LR["LayerRenderer.swift"]
  LR --> GC["GPUCanvas.swift"]
  MCP["CompositorMCP/main.swift"] --> ES
```

## Essayer
```bash
brew install --cask robbietilton-compositor
```
Ou ouvrir `Compositor.xcodeproj` et lancer le schéma Compositor.

## Coût et pièges
Gratuit, MIT. macOS 26 minimum, Mac Apple silicon ; Xcode 26 pour compiler. Anglais seulement. Import PSD en 8 bits RVB, pas de CMJN. Les ports Windows et Linux sont non officiels.

## Ce que ce n'est pas
Pas multiplateforme officiellement : macOS seulement. Pas un remplaçant complet de Photoshop (aucun CMJN, vecteurs et texte vertical PSD aplatis).

## Alternatives
CompositorWindows, Composa et CompositorLX : ports non officiels pour Windows et Linux.

## Pour toi
Surveiller : utile seulement si tu es sur Mac Apple silicon et veux piloter un éditeur par MCP ; mainteneur unique.

