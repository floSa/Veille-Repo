---
schema: 1
depot: reown-com/reown-swift
source_readme_sha: bdb7290e7b85c044
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier, dépend d'un SaaS]
verdict: ignorer
---

# reown-com/reown-swift

> **SDK Swift** WalletKit et AppKit pour relier des applications iOS à des portefeuilles crypto.

## Le problème
Implémenter soi-même le protocole WalletConnect v2 sur iOS est complexe.

## Ce que ça fait vraiment
AppKit gère l'interface de connexion, puis les requêtes passent par WalletConnectSign et WalletConnectRelay.
Des applications exemples, des tests unitaires et des scénarios Maestro accompagnent le code.

## Comment c'est branché
```mermaid
flowchart TD
  PKG["Package.swift"] --> SIGN["WalletConnectSign"]
  KIT["ReownAppKit"] --> SIGN
  KIT --> KUI["ReownAppKitUI"]
  SIGN --> RELAY["WalletConnectRelay"]
  WAL["Example/WalletApp"] --> KIT
  DAPP["Example/DApp"] --> KIT
```

## Essayer
Ajouter la dépendance via Swift Package Manager ou CocoaPods (`pod 'reown-swift'`), puis ouvrir `Example/ExampleApp.xcodeproj`.

## Coût et pièges
Un PROJECT_ID obtenu sur le tableau de bord WalletConnect est requis. Xcode donc un Mac. Le coût du service n'est pas documenté.

## Ce que ce n'est pas
Ce n'est pas un portefeuille complet.
La connexion dépend du relais WalletConnect ; la licence n'est pas identifiée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : SDK Web3 mobile, sans rapport avec la data ou le MLOps.

