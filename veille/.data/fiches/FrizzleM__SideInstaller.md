---
schema: 1
depot: FrizzleM/SideInstaller
source_readme_sha: 694f331ca43aa38d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# FrizzleM/SideInstaller

> **Application iOS** qui installe SideStore et LiveContainer sur l'iPhone, sans ordinateur.

## Le problème
Installer SideStore exige en général un PC ou un Mac, que beaucoup n'ont pas.

## Ce que ça fait vraiment
Gère sur l'appareil l'appairage, la connexion au compte Apple, la signature et l'installation de SideStore, avec LiveContainer en option. Interface SwiftUI, cœur en Rust. Gestion des certificats.

## Comment c'est branché
```mermaid
flowchart TD
  V["ContentView.swift"] --> E["Engine.swift"]
  E --> P["PairingController.swift"]
  E --> D["SideStoreDownloader.swift"]
  E --> FFI["rust-core lib.rs"]
  FFI --> A["account.rs"]
  A --> S["apple_session.rs"]
```

## Essayer
Aucune commande documentée : installation depuis la page officielle sideinstaller.net, avec LocalDevVPN actif.

## Coût et pièges
Vous saisissez vos identifiants Apple : n'utiliser que les sources officielles, des copies malveillantes existent. Sur iOS 18.0 à 26.7, un fichier d'appairage obtenu sur PC reste nécessaire ; iOS 17 et avant n'est pas pris en charge. La redistribution des binaires est interdite sans accord.

## Ce que ce n'est pas
Pas un jailbreak ni une boutique d'applications. La promesse de confidentialité porte sur ce dépôt, pas sur les forks.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : installation d'applications sur iPhone, hors métier, et qui manipule vos identifiants Apple.

