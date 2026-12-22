---
schema: 1
depot: CocoaPods/CocoaPods
source_readme_sha: b0a0c8638e152ce9
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# CocoaPods/CocoaPods

> **Gestionnaire de dépendances** historique des projets Xcode, désormais en mode maintenance.

## Le problème
Intégrer et mettre à jour à la main des bibliothèques Cocoa et leurs dépendances est pénible.

## Ce que ça fait vraiment
Lit un `Podfile`, résout récursivement les dépendances, télécharge les sources.
Crée et entretient un espace de travail Xcode pour compiler le tout.
Gère les sources git, svn, mercurial, bazaar et les archives HTTP.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/pod"] --> CMD["command.rb"]
  CFG["config.rb"] --> CMD
  CMD --> CORE["lib/cocoapods.rb"]
  OVR["core_overrides.rb"] --> CORE
  UNIT["spec/unit"] --> CORE
```

## Essayer
Aucune commande documentée dans le README ; il renvoie au guide d'installation.

## Coût et pièges
Outil Ruby, sous macOS avec Xcode. Plus de développement actif.

## Ce que ce n'est pas
Pas un choix d'avenir pour un nouveau projet, d'après son propre avertissement.
Pas un outil pour d'autres langages.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : en maintenance et réservé au développement Apple.

