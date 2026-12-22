---
schema: 1
depot: xanderfrangos/twinkle-tray
source_readme_sha: aefde7b74921a46c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# xanderfrangos/twinkle-tray

> **Règle la luminosité** des écrans externes depuis la barre des tâches de Windows.

## Le problème
Windows ne pilote pas la luminosité des moniteurs externes : il faut passer par leurs boutons.

## Ce que ça fait vraiment
Curseurs par écran dans la zone de notification.
Réglage selon l'heure ou l'inactivité, raccourcis clavier, contraste via DDC/CI.
Application Electron avec modules natifs DDC/CI et WMI.

## Comment c'est branché
```mermaid
flowchart TD
  EL["electron.js"] --> MON["Monitors.js"]
  MON --> DDC["node-ddcci"]
  MON --> WMI["wmi-bridge"]
  EL --> PAN["panel.js"]
  PAN --> BP["BrightnessPanel.jsx"]
  LS["light-sensor.js"] --> EL
```

## Essayer
```bash
winget install xanderfrangos.twinkletray
```

## Coût et pièges
Activer DDC/CI sur le moniteur. Certains docks, VGA/DVI ou modèles d'écran réagissent mal.

## Ce que ce n'est pas
Rien pour Linux ou macOS. Les paquets Chocolatey et Scoop sont non officiels.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer côté métier : petit confort de bureau Windows.

