---
schema: 1
depot: fyne-io/fyne
source_readme_sha: 29921335d5826361
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# fyne-io/fyne

> **Boîte à outils graphique** en Go pour applications de bureau et mobiles avec un seul code.

## Le problème
Faire une interface en Go pour plusieurs systèmes oblige à jongler entre des bibliothèques natives.
Le code se duplique.

## Ce que ça fait vraiment
Fournit widgets, conteneurs, mises en page, thèmes et liaison de données.
Des pilotes bureau, mobile et embarqué rendent l'interface.
La commande `fyne` empaquette, installe et prépare les versions Android et iOS.
Un mode de simulation mobile est disponible.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> WID["widget"]
  WID --> CON["container et layout"]
  WID --> CAN["canvas"]
  WID --> THM["theme"]
  CAN --> DRV["driver"]
  DRV --> PNT["internal/painter"]
```

## Essayer
```bash
go get fyne.io/fyne/v2@latest
go mod tidy
go run main.go
go install fyne.io/demo@latest
demo
```

## Coût et pièges
Go 1.22 ou plus, un compilateur C et les outils du système ; première compilation sous Windows jusqu'à 10 minutes.
La publication sur iOS demande un Mac et un compte développeur.

## Ce que ce n'est pas
Pas une solution web ni Python.
L'aspect est propre à Fyne, pas celui des composants natifs.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tes outils sont en Go : pour une interface data, l'écosystème Python te coûtera moins.

