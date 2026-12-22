---
schema: 1
depot: Whisky-App/Whisky
source_readme_sha: 58f229c5dda35630
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, archivé, dernier commit ancien]
verdict: ignorer
---

# Whisky-App/Whisky

> **Interface macOS** autour de Wine pour lancer des logiciels et jeux Windows sur Mac.

## Le problème
Configurer Wine sur Apple Silicon à la main est difficile.

## Ce que ça fait vraiment
Une interface SwiftUI crée et gère des « bottles » où installer des applications Windows.
La logique est dans `WhiskyKit` ; une commande `WhiskyCmd` et une extension de vignettes la réutilisent.
S'appuie sur CrossOver 22.1.1 et le Game Porting Toolkit d'Apple.

## Comment c'est branché
```mermaid
flowchart TD
  CV["ContentView.swift"] --> VM["BottleVM.swift"]
  VM --> BOT["Bottle.swift"]
  BOT --> WINE["Wine.swift"]
  SET["SetupView.swift"] --> INS["WhiskyWineInstaller.swift"]
  CMD["WhiskyCmd/Main.swift"] --> BOT
```

## Essayer
```bash
brew install --cask whisky
```

## Coût et pièges
Puce Apple Silicon et macOS Sonoma 14.0 ou plus. Plus maintenu : des applications peuvent cesser de fonctionner à tout moment.

## Ce que ce n'est pas
Pas une machine virtuelle Windows.
Aucun correctif à attendre : dépôt archivé.

## Alternatives
CrossOver (CodeWeavers) : solution maintenue sur laquelle Whisky s'appuie, soutenue par le README.

## Pour toi
À ignorer : archivé et sans rapport avec la data.

