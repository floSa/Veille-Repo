---
schema: 1
depot: Automattic/pocket-casts-ios
source_readme_sha: 4e90962374f3a7af
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# Automattic/pocket-casts-ios

> **Code** de l'application de podcasts Pocket Casts pour iPhone, Apple Watch et Apple TV.

## Le problème
Écouter et synchroniser ses podcasts sur plusieurs appareils Apple.

## Ce que ça fait vraiment
Plusieurs cibles Apple (iOS, Watch, TV, widgets, App Clip, intents) partagent un paquet Swift. Base exportable pour le débogage, serveur décrit en Protocol Buffers.

## Comment c'est branché
```mermaid
flowchart TD
  I["podcasts iOS"] --> M["Modules/Sources"]
  W["Watch App"] --> M
  TV["TV App"] --> M
  WG["WidgetExtension"] --> M
  CI[".buildkite/pipeline.yml"] --> F["fastlane/Fastfile"]
  T["PocketCastsTests"] --> I
```

## Essayer
```bash
gem install bundler
make install_dependencies
bundle exec pod install
```

## Coût et pièges
Mac et Xcode requis ; les fichiers protobuf du serveur ne sont pas dans ce dépôt. Offre payante de l'application non décrite ici.

## Ce que ce n'est pas
Ni le serveur de synchronisation ni la version Android.

## Alternatives
non documenté

## Pour toi
À ignorer pour la data et l'IA : intéressant seulement comme exemple d'architecture Swift multi-cibles.

