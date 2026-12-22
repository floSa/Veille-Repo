---
schema: 1
depot: Homebrew/BrewUI
source_readme_sha: 24b9003ae5d9d740
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Homebrew/BrewUI

> **Interface graphique macOS officielle de Homebrew, pour qui évite le terminal.**

## Le problème
Découvrir et mettre à jour des paquets en ligne de commande rebute certains utilisateurs.
Les interfaces tierces masquent parfois ce qui est exécuté.

## Ce que ça fait vraiment
Une application SwiftUI pour chercher, installer et mettre à jour des paquets.
Elle pilote la commande `brew` et l'API JSON de Homebrew.
Diagnostics, configuration, console des commandes et état des services en lecture seule.

## Comment c'est branché
```mermaid
flowchart TD
  ui["MainWindowView.swift"] --> repo["BrewRepositories"]
  repo --> cmd["BrewCommandService.swift"]
  cmd --> brew["brew CLI"]
  repo --> apic["BrewAPIClient.swift"]
  apic --> json["API JSON Homebrew"]
  ui --> helper["HomebrewUpgradeHelper"]
```

## Essayer
```bash
brew install --cask homebrew-app
```

## Coût et pièges
macOS seulement, licence AGPL-3.0.
Les options se règlent dans `brew.env` : les alias et variables du shell sont ignorés.

## Ce que ce n'est pas
Ce n'est pas un remplaçant de Homebrew.
Ce n'est pas utilisable sous Linux.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : tu pilotes déjà tes paquets au terminal, et l'application ne concerne que macOS.

