---
schema: 1
depot: lzhgus/Capso
source_readme_sha: fac69b0edd36af22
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

# lzhgus/Capso

> **Capture et enregistrement d'écran natif macOS**, libre, alternative à CleanShot X.

## Le problème
Les bons outils de capture sur macOS sont payants. L'outil intégré manque d'annotation, d'OCR et d'historique.

## Ce que ça fait vraiment
Captures de zone, fenêtre et défilement, annotation, embellissement, enregistrement MP4 ou GIF avec webcam, OCR, traduction, historique. Partage optionnel vers votre propre bucket Cloudflare R2. Briques réutilisables en paquets Swift.

## Comment c'est branché
```mermaid
flowchart TD
  M["MenuBarController.swift"] --> C["CaptureCoordinator.swift"]
  C --> SM["ScreenCaptureManager.swift"]
  C --> Q["QuickAccessWindow.swift"]
  Q --> A["AnnotationEditorWindow.swift"]
  M --> O["OCRCoordinator.swift"]
  C --> H["HistoryStore.swift"]
```

## Essayer
```bash
brew tap lzhgus/tap
brew install --cask capso
```

## Coût et pièges
macOS 15.0 minimum, permissions d'écran, caméra et micro. La compilation demande Xcode 16 et XcodeGen. Le stockage R2 est à votre charge au-delà du palier gratuit.

## Ce que ce n'est pas
Pas multiplateforme. Pas de service d'hébergement de captures ; les autres fournisseurs que R2 sont annoncés mais pas livrés.

## Alternatives
- CleanShot X : payant, comparé dans le README.
- Cap : payant, basé sur Tauri.
- Shottr : moins cher, sans enregistrement.

## Pour toi
Surveiller si vous êtes sur Mac : utile pour documenter des démos et des tableaux de bord, inutile ailleurs.

