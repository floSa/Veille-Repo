---
schema: 1
depot: KasemJaffer/receive_sharing_intent
source_readme_sha: 53b8d20ba2e27828
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# KasemJaffer/receive_sharing_intent

> **Plugin Flutter pour recevoir textes, liens et fichiers partagés par d'autres applications.**

## Le problème
Apparaître dans le menu de partage d'Android et iOS impose du code natif différent sur chaque plateforme.

## Ce que ça fait vraiment
Transmet à Dart les contenus partagés, à froid comme à chaud, sous forme d'objets `SharedMediaFile`. Android SDK 21+ et iOS 13+, avec Share Extension et interface de saisie intégrée.

## Comment c'est branché
```mermaid
flowchart TD
  EX["example/lib/main.dart"] --> API["receive_sharing_intent.dart"]
  API --> CH["receive_sharing_intent_mobile.dart"]
  CH --> MD["shared_media_file.dart"]
  CH --> KT["ReceiveSharingIntentPlugin.kt"]
  CH --> SW["ReceiveSharingIntentPlugin.swift"]
  VC["RSIShareViewController.swift"] --> SW
```

## Essayer
```bash
flutter config --enable-swift-package-manager
```
Ajouter ensuite `receive_sharing_intent` au `pubspec.yaml`.

## Coût et pièges
Configuration iOS longue (extension, App Groups, ordre des phases de build). Distribution Swift Package uniquement, sans CocoaPods. 266 issues ouvertes.

## Ce que ce n'est pas
N'envoie rien vers d'autres applications : il ne fait que recevoir. Pas de prise en charge desktop ou web.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si tu développes une application mobile Flutter.

