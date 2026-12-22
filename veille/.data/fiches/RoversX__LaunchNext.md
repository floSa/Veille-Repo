---
schema: 1
depot: RoversX/LaunchNext
source_readme_sha: d9d4116bfcc5f661
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# RoversX/LaunchNext

> Lanceur d'applications qui rétablit le Launchpad disparu, pour les utilisateurs de macOS Tahoe.

## Le problème
macOS Tahoe a retiré le Launchpad classique.
Dossiers, positions et organisation personnelle sont perdus.

## Ce que ça fait vraiment
Il importe la base SQLite de l'ancien Launchpad pour recréer dossiers et positions.
Il propose recherche approximative, coins actifs, gestes au trackpad et affichage compact ou plein écran.
Une interface CLI et TUI permet de gérer la disposition.
Il se met à jour lui-même et sauvegarde la disposition.

## Comment c'est branché
```mermaid
flowchart TD
  imp["NativeLaunchpadImporter.swift"] --> store["AppStore.swift"]
  view["LaunchpadView.swift"] --> store
  set["SettingsView.swift"] --> store
  search["FuzzyMatcher.swift"] --> view
  cli["LaunchNextCLI.swift"] --> store
  up["SwiftUpdater.swift"] --> view
```

## Essayer
```bash
brew tap RoversX/homebrew-tap
brew install --cask launchnext
```

## Coût et pièges
Gratuit ; macOS 26 ou plus, Xcode 26 pour compiler.
La signature Apple peut ne pas être renouvelée et imposer de lever la quarantaine.

## Ce que ce n'est pas
Pas un lanceur multiplateforme.
Les gestes natifs sont annoncés comme expérimentaux.

## Alternatives
- LaunchNow : le projet d'origine, sous la même licence GPL-3.0, dont celui-ci est dérivé.

## Pour toi
À ignorer : confort d'interface macOS, sans lien avec la data ou le MLOps.

