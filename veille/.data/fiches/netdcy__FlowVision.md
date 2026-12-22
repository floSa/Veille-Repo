---
schema: 1
depot: netdcy/FlowVision
source_readme_sha: ac9ca1f658d8ef84
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# netdcy/FlowVision

> **Visionneuse d'images** et de vidéos en cascade pour macOS, avec gestion de fichiers.

## Le problème
Parcourir de gros dossiers d'images avec le Finder est lent et peu lisible.

## Ce que ça fait vraiment
Affichage en cascade, gestes au clic droit pour passer d'un dossier à l'autre, mode récursif et lecture vidéo avec HDR.
Optimisations pour les dossiers très remplis et mise à l'échelle qui réduit le moiré.
Aucune connexion Internet.

## Comment c'est branché
```mermaid
flowchart TD
  ad["AppDelegate.swift"] --> vc["ViewController.swift"]
  vc --> fsys["FileSystem.swift"]
  vc --> lay["LayoutManagement.swift"]
  lay --> ccv["CustomCollectionView.swift"]
  ccv --> img["ImageProcess.swift"]
  ccv --> vid["VideoProcess.swift"]
  vid --> ff["FFmpegKit.swift"]
```

## Essayer
```bash
brew install flowvision
```

## Coût et pièges
Gratuit, macOS 11 minimum. La compilation demande Xcode 15.2 et un binaire ffmpeg-kit, projet arrêté dont l'auteur ne propose qu'une copie de sauvegarde.

## Ce que ce n'est pas
Ce n'est pas un éditeur d'images ni un outil d'annotation.
Il n'existe que sur macOS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile seulement pour feuilleter un jeu d'images sur Mac ; sans annotation, il n'aide pas à préparer des données.

