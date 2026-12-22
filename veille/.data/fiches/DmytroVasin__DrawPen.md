---
schema: 1
depot: DmytroVasin/DrawPen
source_readme_sha: 80ea353174e39269
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# DmytroVasin/DrawPen

> Outil de bureau pour dessiner par-dessus l'écran pendant une démonstration ou une présentation.

## Le problème
Montrer un point précis en partage d'écran avec la seule souris est peu lisible.

## Ce que ça fait vraiment
Un raccourci global bascule entre dessin et pointeur. Stylo, formes, texte, surligneur, pointeur laser, gomme et tableau blanc sont accessibles au clavier. C'est une application Electron avec fenêtres de dessin, de réglages et d'à propos.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main/index.js"] --> PAGE["app_page/index.js"]
  PAGE --> APP["Application.js"]
  APP --> DESK["DrawDesk.js"]
  APP --> BAR["ToolBar.js"]
  DESK --> FIG["drawer/figures.js"]
  MAIN --> SET["Settings.js"]
  FORGE["forge.config.js"] --> WP["tools/webpack/main.js"]
```

## Essayer
```bash
brew install --cask drawpen
scoop bucket add extras
scoop install extras/drawpen
```

## Coût et pièges
Gratuit, MIT. Sous Linux avec Wayland, un plantage au démarrage est signalé ; contournement avec `drawpen --ozone-platform=x11`.

## Ce que ce n'est pas
Ce n'est pas un outil de capture ou d'enregistrement d'écran, ni un tableau blanc collaboratif.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Pratique pour commenter un notebook ou un tableau de bord en réunion, à installer seulement si tu fais souvent des démonstrations.

