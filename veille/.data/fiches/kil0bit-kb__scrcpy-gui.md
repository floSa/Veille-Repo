---
schema: 1
depot: kil0bit-kb/scrcpy-gui
source_readme_sha: dfdd925ef445dd7d
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kil0bit-kb/scrcpy-gui

> **Interface graphique pour scrcpy**, pour piloter un téléphone Android depuis l'ordinateur.

## Le problème
scrcpy se configure en ligne de commande avec de nombreuses options à retenir.

## Ce que ça fait vraiment
Application Tauri et React : appairage sans fil, historique, clavier et souris HID, mode webcam, bureau virtuel, envoi de fichiers et d'APK, mise à jour du binaire scrcpy.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/App.tsx"] --> CP["ControlPanel.tsx"]
  CP --> H["useScrcpy.ts"]
  H --> C["commands.rs"]
  C --> L["lib.rs"]
  L --> S["shortcuts.rs"]
  L --> G["grab.rs"]
```

## Essayer
```bash
npm install
npm run tauri dev
npm run tauri build
```

## Coût et pièges
La compilation demande Node 18+, Rust et les prérequis Tauri. Activer le débogage USB ouvre le téléphone à l'ordinateur.

## Ce que ce n'est pas
Pas un remplaçant de scrcpy, qui reste le moteur. Le README ne décrit aucune automatisation ni API.

## Alternatives
- scrcpy de Genymobile : le moteur, utilisable seul en ligne de commande.

## Pour toi
Ignorer : confort pour le développement mobile, sans apport data.

