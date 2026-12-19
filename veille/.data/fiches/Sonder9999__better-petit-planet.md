---
schema: 1
depot: Sonder9999/better-petit-planet
source_readme_sha: f3d0488c3325b2f5
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Sonder9999/better-petit-planet

> Boîte à outils de bureau sous Windows pour le jeu Petit Planet : auto-pickup, pêche, musique.

## Le problème
Ramassage, pêche, capture d'insectes et jeu d'instruments sont répétitifs dans ce jeu.

## Ce que ça fait vraiment
Application .NET 8 et WPF. Elle capture l'écran, lit le texte avec PP-OCRv3 via ONNX Runtime et DirectML, puis simule les touches. Des modèles YOLO11 (pêche, arbres, fleurs) sont en bêta. Elle joue de la musique à partir de fichiers JSON ou MIDI, avec une portée flottante. Installateur avec mises à jour incrémentales (patch de 5 Mo).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["Capture d'écran Windows"] --> B["OCR PP-OCRv3 DirectML"]
  A --> C["YOLO11 ONNX"]
  B --> D["AutoPick"]
  C --> E["Pêche, arbres, fleurs"]
  D --> F["Simulation clavier souris"]
```

## Essayer
```powershell
powershell -ExecutionPolicy Bypass -File .\setup_dev_assets.ps1 -UseMirror
```

## Coût et pièges
Gratuit. Lancer en administrateur, jeu au premier plan, testé surtout en 2K. Modèles et partitions à télécharger depuis les releases pour compiler. Risque de compte, dit le README.

## Ce que ce n'est pas
Pas un outil général de vision : tout est lié à un seul jeu. Beaucoup de fonctions sont en bêta.

## Alternatives
- BetterGI : source d'inspiration pour l'interface et les déclencheurs.

## Pour toi
Ignorer : exemple de vision plus OCR local sur GPU, mais attaché à un jeu et à Windows.

