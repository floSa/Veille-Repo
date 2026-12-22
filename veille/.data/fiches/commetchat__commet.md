---
schema: 1
depot: commetchat/commet
source_readme_sha: 5a43b8936654c1d1
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# commetchat/commet

> **Client de messagerie** Matrix pour Windows, Linux et Android, avec chiffrement de bout en bout.

## Le problème
Les clients Matrix offrent souvent soit peu de fonctions, soit une interface chargée.
Les messageries propriétaires posent des questions de vie privée.

## Ce que ça fait vraiment
Il propose chiffrement, fils, espaces, comptes multiples, émojis personnalisés et recherche dans les salons chiffrés.
L'application Flutter s'appuie sur le kit Tiamat et du code Rust.
macOS et iOS sont prévus plus tard.

## Comment c'est branché
```mermaid
flowchart TD
  M["commet/lib/main.dart"] --> L["commet/lib"]
  L --> T["tiamat/lib"]
  L --> RB["rust/rust_builder"]
  RB --> RR["rust/rust"]
  L --> MW["matrix_widget_api"]
  MW --> CAL["widgets/calendar"]
```

## Essayer
```bash
cd commet
flutter pub get
dart run scripts/codegen.dart
flutter run --dart-define BUILD_MODE=debug --dart-define PLATFORM=linux
```

## Coût et pièges
Gratuit, avec un compte sur un serveur Matrix. Compiler demande Flutter 3.47.9, Rust et plusieurs bibliothèques système.

## Ce que ce n'est pas
Pas un serveur Matrix. iOS et macOS ne sont pas encore pris en charge.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer sauf si ton équipe utilise Matrix, car l'outil n'apporte rien au travail data ou IA.

