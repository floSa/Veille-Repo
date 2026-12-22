---
schema: 1
depot: lichess-org/mobile
source_readme_sha: 8d0f5212d082202e
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# lichess-org/mobile

> **Application mobile** officielle de Lichess, réécrite en Flutter, pour joueurs et contributeurs.

## Le problème
Jouer aux échecs sur Lichess depuis un téléphone demande un client mobile dédié.
Le README présente ce dépôt comme la deuxième itération de ce client.

## Ce que ça fait vraiment
Application Flutter pour Android et iOS, avec des couches vue, modèle, base locale et réseau sous `lib/src`.
Le code généré (dont les traductions) passe par `build_runner`.
Les publications vont sur Play Store et F-Droid.

## Comment c'est branché
```mermaid
flowchart TB
  A1["lib/src/view"] --> B1["lib/src/app.dart"]
  A2["lib/src/widgets"] --> B1
  B1 --> C1["lib/src/db"]
  B1 --> C2["lib/src/network"]
  B1 --> D1["android"]
  B1 --> D2["ios"]
```

## Essayer
```bash
flutter pub get
dart run build_runner build
flutter run -d all
flutter test
```

## Coût et pièges
Flutter doit être installé, avec les environnements Android ou iOS.
Licence GPL-3.0 : un code dérivé distribué doit rester sous la même licence.

## Ce que ce n'est pas
Ce n'est pas le serveur Lichess ni un moteur d'échecs autonome.
Les fichiers de traduction générés ne se modifient pas à la main.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf envie d'étudier une application Flutter de taille réelle : rien ici ne touche à la data ou à l'IA.

