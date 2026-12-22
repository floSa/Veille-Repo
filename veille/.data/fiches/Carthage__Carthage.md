---
schema: 1
depot: Carthage/Carthage
source_readme_sha: ef4e9c4b868dbf63
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# Carthage/Carthage

> **Gestionnaire de dépendances** décentralisé pour projets Xcode, qui compile des frameworks binaires.

## Le problème
Intégrer des bibliothèques tierces dans Xcode à la main est laborieux.
Un gestionnaire centralisé modifie le projet à ta place.

## Ce que ça fait vraiment
Lit un `Cartfile`, résout les versions, récupère les sources par Git et compile avec `xcodebuild`.
Produit des XCFrameworks que tu ajoutes toi-même au projet ; `Cartfile.resolved` fige les versions.
Peut télécharger des binaires déjà compilés.

## Comment c'est branché
```mermaid
flowchart TD
  MN["main.swift"] --> UP["Update.swift"]
  UP --> PR["Project.swift"]
  PR --> CF["Cartfile.swift"]
  PR --> RS["Resolver.swift"]
  PR --> GT["Git.swift"]
  PR --> XC["Xcode.swift"]
```

## Essayer
```bash
brew install carthage
carthage update --use-xcframeworks
carthage bootstrap
```

## Coût et pièges
Nécessite macOS et Xcode. Seuls les frameworks sont gérés, pas les bibliothèques statiques classiques ; l'intégration reste manuelle.

## Ce que ce n'est pas
Pas de registre central de paquets : la découverte est plus difficile.
Ce n'est pas un outil multiplateforme.

## Alternatives
CocoaPods : plus automatisé, crée l'espace de travail Xcode à ta place.

## Pour toi
À ignorer : réservé au développement Apple, sans usage data ou MLOps.

