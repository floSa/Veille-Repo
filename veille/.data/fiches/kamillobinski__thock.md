---
schema: 1
depot: kamillobinski/thock
source_readme_sha: 5a0f57669734eb9b
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kamillobinski/thock

> **Utilitaire** macOS qui joue des sons de clavier mécanique à chaque frappe.

## Le problème
Un clavier silencieux ne donne pas le retour sonore des interrupteurs mécaniques.

## Ce que ça fait vraiment
Moteur audio en Swift sur AudioQueue, pour limiter la latence.
Packs de sons décrits en JSON, ajoutables par dépôt d'un dossier.
Coupe le son pendant la lecture d'Apple Music, Spotify ou VLC ; pilotage par CLI et extension Raycast.

## Comment c'est branché
```mermaid
flowchart TD
  AD["AppDelegate.swift"] --> VW["Views/"]
  VW --> MG["Managers/"]
  MG --> SV["Services/"]
  MG --> HP["Helpers/"]
  HP --> MD["Models/ Soundpack"]
  CLI["cli/thock-cli"] --> MG
```

## Essayer
```sh
brew install --cask kamillobinski/thock/thock
```

## Coût et pièges
Gratuit, macOS 13.5 ou plus récent. Une application qui écoute le clavier demande des permissions sensibles.

## Ce que ce n'est pas
Pas un remappeur de touches, et rien pour Linux ou Windows.

## Alternatives
Non documenté dans le README (des alternatives payantes sont évoquées sans être nommées).

## Pour toi
À ignorer : c'est un confort de poste macOS, sans rapport avec les données, les modèles ou le déploiement.

