---
schema: 1
depot: Yummypets/YPImagePicker
source_readme_sha: 08a41dad6d4efd89
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Yummypets/YPImagePicker

> **Sélecteur photo et vidéo façon Instagram** en Swift, pour développeurs d'applications iOS.

## Le problème
Le choix, la capture, le recadrage et le filtrage de médias sont pénibles à réécrire dans chaque application.

## Ce que ça fait vraiment
Fournit un contrôleur avec bibliothèque, photo et vidéo.
Propose recadrage, filtres, albums, sélection multiple, coupe vidéo et choix de couverture.
Un seul rappel `didFinishPicking` traite tous les cas.
La configuration passe par `YPImagePickerConfiguration`, et une vingtaine de langues sont fournies.

## Comment c'est branché
```mermaid
flowchart TD
  EX["ExampleViewController.swift"] --> YPI["Source/YPImagePicker.swift"]
  CFG["Source/Configuration"] --> YPI
  YPI --> PAG["Source/Pages"]
  PAG --> FIL["Source/Filters"]
  PAG --> HLP["Source/Helpers"]
  PAG --> RSC["Source/Resources"]
```

## Essayer
```bash
pod repo update
pod try YPImagePicker
```

## Coût et pièges
Il faut un Mac et un projet iOS 12 ou plus, avec CocoaPods ou Swift Package Manager.
Trois clés `plist` (caméra, photothèque, micro) sont obligatoires.

## Ce que ce n'est pas
Pas multiplateforme : iOS seulement. Aucun traitement d'image par modèle n'est décrit.

## Alternatives
- Fusuma : le projet d'origine, plus limité d'après le README.

## Pour toi
À ignorer : composant d'interface iOS, sans rapport avec ton périmètre data et IA.

