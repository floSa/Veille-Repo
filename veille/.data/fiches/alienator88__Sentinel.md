---
schema: 1
depot: alienator88/Sentinel
source_readme_sha: b1b52a8b6a853e08
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# alienator88/Sentinel

> **Interface** macOS pour piloter Gatekeeper, lever la quarantaine et signer des applications.

## Le problème
Les commandes de quarantaine et de signature de macOS sont peu commodes au terminal.

## Ce que ça fait vraiment
Glisser une application la sort de quarantaine ou la signe en ad hoc ; une extension Finder offre le clic droit. Mise à jour intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  A["SentinelApp.swift"] --> D["Dashboard.swift"]
  D --> DD["DropDelegates.swift"]
  DD --> S["Script.swift"]
  S --> G["Gatekeeper.swift"]
  F["FinderOpen.swift"] --> AG["AppGroupDefaults.swift"]
  AG --> ST["AppState.swift"]
```

## Essayer
```bash
brew install alienator88-sentinel
```

## Coût et pièges
Développement en pause, sans Mac chez l'auteur. Lever la quarantaine d'un logiciel inconnu supprime une protection.

## Ce que ce n'est pas
Ni un antivirus ni une notarisation Apple.

## Alternatives
non documenté

## Pour toi
À ignorer : projet en pause qui affaiblit une protection pour un gain que le terminal offre déjà.

