---
schema: 1
depot: oguzhnatly/flutter_carplay
source_readme_sha: 9ba2746eb9d9af5a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# oguzhnatly/flutter_carplay

> **Ajoute des écrans CarPlay et Android Auto à une application Flutter existante.**

## Le problème
Les écrans de voiture imposent des gabarits natifs que Flutter ne sait pas afficher.
Les écrire en Swift et Kotlin double le travail.

## Ce que ça fait vraiment
Les gabarits se décrivent en Dart puis passent par canaux de méthodes aux plugins Swift et Kotlin.
Les sélections reviennent en callbacks.
Les arbres CarPlay (`CP`) et Android Auto (`AA`) sont distincts.

## Comment c'est branché
```mermaid
flowchart TD
  FC["flutter_carplay.dart"] --> CC["carplay_controller.dart"]
  FC --> AAC["android_auto_controller.dart"]
  CC --> SW["SwiftFlutterCarplayPlugin.swift"]
  AAC --> PL["FlutterAndroidAutoPlugin.kt"]
  PL --> SVC["AndroidAutoService.kt"]
  EX["example/lib/main.dart"] --> FC
```

## Essayer
```sh
flutter pub add flutter_carplay
```

## Coût et pièges
Apple doit approuver l'entitlement CarPlay ; Google a ses exigences de catégorie et de distribution.
Le service Android accepte tous les hôtes : à restreindre avant publication.

## Ce que ce n'est pas
Pas un rendu de widgets Flutter en voiture, ni un support d'Android Automotive OS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : développement mobile embarqué, loin de la data.

