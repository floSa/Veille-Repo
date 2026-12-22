---
schema: 1
depot: mikker/LeaderKey.app
source_readme_sha: a0431e3591463a7d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# mikker/LeaderKey.app

> **Lanceur macOS** à séquences de touches imbriquées, pour les utilisateurs amoureux du clavier.

## Le problème
Taper le nom d'une application est lent, et les raccourcis globaux offrent peu de combinaisons.

## Ce que ça fait vraiment
Une touche leader puis des frappes parcourent un arbre de raccourcis : lancer une application, couper le son, agrandir une fenêtre.
Configuration en JSON ou dans l'interface.
Un schéma d'URL `leaderkey://` permet de le piloter depuis des scripts.

## Comment c'est branché
```mermaid
flowchart TD
  AD["AppDelegate.swift"] --> CT["Controller.swift"]
  CT --> EV["Events.swift"]
  EV --> US["UserState.swift"]
  US --> UC["UserConfig.swift"]
  US --> CR["CommandRunner.swift"]
  UR["URLSchemeHandler.swift"] --> CT
```

## Essayer
```bash
brew install leader-key
open "leaderkey://config-reload"
```

## Coût et pièges
Gratuit, macOS seulement. Les commandes shell exigent un `PATH` exporté dans `~/.zshenv` ou `~/.bash_profile`.

## Ce que ce n'est pas
L'auteur annonce que Tuna le remplace et concentre ses efforts là-dessus.
Pas un lanceur complet à recherche.

## Alternatives
Tuna : lanceur complet du même auteur, qui intègre Leader Key.

## Pour toi
À ignorer : confort de poste macOS sans rapport avec la data, et l'auteur a déplacé son effort vers Tuna.

