---
schema: 1
depot: thsnkhn/harbor
source_readme_sha: 31b79ddacb368258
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

# thsnkhn/harbor

> **Gestionnaire de téléchargements** natif macOS, local, pour HTTP, médias et torrents.

## Le problème
Les gestionnaires de téléchargement sur Mac imposent souvent compte, abonnement ou interface web.
Liens, médias et torrents demandent des outils séparés.

## Ce que ça fait vraiment
Application SwiftUI : téléchargements directs, médias publics avec choix du format, magnets et fichiers `.torrent`.
Elle gère file persistante, limites de débit, dossiers surveillés, Quick Look et mises à jour Sparkle.
Un schéma `harbor://` permet de lui passer une URL.

## Comment c'est branché
```mermaid
flowchart TD
  APP["HarborApp.swift"] --> C["DownloadCenter"]
  EXT["Extension Safari"] --> H["URL handoff"]
  H --> ADD["Ajout"]
  ADD --> C
  C --> D["Téléchargement direct"]
  C --> M["Médias"]
  C --> T["Torrents"]
```

## Essayer
```sh
brew tap thsnkhn/harbor
brew install --cask harbor
open 'harbor://download?url=https%3A%2F%2Fexample.com%2Ffile.zip'
```

## Coût et pièges
macOS uniquement, gratuit, GPL-3.0.
Les torrents exposent ton adresse aux pairs ; respecte les droits des contenus.

## Ce que ce n'est pas
Ce n'est pas un service cloud ni un outil multiplateforme.
Ce n'est pas un outil d'ingestion de données automatisé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : confort personnel sur Mac, sans apport pour des pipelines.

