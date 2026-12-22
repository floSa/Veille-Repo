---
schema: 1
depot: antigluten/amgi
source_readme_sha: 3f92436fb353b9f9
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# antigluten/amgi

> **Client iOS de cartes mémoire compatible Anki, hors ligne et synchronisable.**

## Le problème
Réviser ses paquets Anki sur iPhone avec un client libre et un serveur de synchronisation au choix.

## Ce que ça fait vraiment
Interface SwiftUI au-dessus du moteur Rust officiel d'Anki, relié par FFI et protobuf : planification FSRS, synchronisation, recherche, modèles. Ajoute un lecteur EPUB avec dictionnaire hors ligne, des widgets et une application Watch.

## Comment c'est branché
```mermaid
flowchart TD
  UI["AmgiFeatures SwiftUI"] --> CLI["AnkiClients"]
  CLI --> SVC["AnkiServices"]
  SVC --> BACK["AnkiBackend.swift"]
  BACK --> PROTO["AnkiProtoBridge"]
  PROTO --> RUST["anki-bridge-rs lib.rs"]
  RUST --> DB["Collection SQLite"]
```

## Essayer
```bash
git clone --recursive https://github.com/antigluten/amgi.git
cd amgi
./scripts/build-xcframework.sh
./scripts/generate-protos.sh
cd AmgiApp && xcodegen generate && cd ..
open AmgiApp/AmgiApp.xcodeproj
```

## Coût et pièges
Mac avec Xcode 26, Rust stable et nightly, protoc et xcodegen. Licence à lire avant toute réutilisation.

## Ce que ce n'est pas
Ce n'est pas l'application officielle d'Anki, et aucune distribution prête à installer n'est décrite dans le README.

## Alternatives
Aucune nommée comme dépôt client dans le README.

## Pour toi
Ignorer, car c'est un outil personnel d'apprentissage sur iOS ; son intérêt technique, un pont Swift-Rust, reste hors de ta pile.

