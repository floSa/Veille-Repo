---
schema: 1
depot: sarensw/MacPacker
source_readme_sha: 939167744a3938cd
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# sarensw/MacPacker

> **Gestionnaire d'archives natif pour macOS**, pour parcourir et extraire sélectivement.

## Le problème
L'outil intégré de macOS oblige à tout extraire pour récupérer un seul fichier.

## Ce que ça fait vraiment
Ouvre plus de 40 formats, parcourt sans extraire, entre dans les archives imbriquées, extrait par glisser-déposer. Modifie les ZIP sur place. Extensions Finder et Quick Look. Détection par signature du fichier.

## Comment c'est branché
```mermaid
flowchart TD
  APP["MacPackerApp.swift"] --> V["ArchiveContentViewer"]
  QL["QuickLookExtension"] --> EX["ArchiveExtractor.swift"]
  V --> EX
  EX --> SEL["ArchiveEngineSelector.swift"]
  SEL --> E7["Archive7ZipEngine.swift"]
  E7 --> C["sevenzip_bridge.cpp"]
```

## Essayer
```bash
brew install --cask macpacker
```

## Coût et pièges
macOS 14.6 minimum. La compilation demande Xcode 16 et un clonage avec sous-modules. La version App Store arrive quelques jours après les autres.

## Ce que ce n'est pas
Pas multiplateforme. L'édition en place se limite au ZIP. Le projet se dit précoce et annonce des changements cassants.

## Alternatives
- 7-Zip : inspiration citée, hors écosystème Mac natif.

## Pour toi
Surveiller si vous travaillez sur Mac : pratique pour extraire un fichier d'une grosse archive de données, sans rôle dans un pipeline.

