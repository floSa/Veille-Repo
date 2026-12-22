---
schema: 1
depot: openfoodfacts/smooth-app
source_readme_sha: 2a4453c0b61ef0b8
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# openfoodfacts/smooth-app

> **Application mobile Flutter** d'Open Food Facts qui scanne les produits alimentaires et les compare.

## Le problème
Comparer des produits en rayon selon la santé, les allergènes ou l'environnement est lent et illisible sur les emballages.

## Ce que ça fait vraiment
Elle scanne un code-barres et indique en vert, rouge ou gris si le produit respecte les préférences choisies.
La fiche produit s'appuie sur la base collaborative Open Food Facts : Nutri-Score, Eco-Score, additifs, allergènes, sel.
On peut compléter un produit inconnu en le photographiant. Les échanges avec l'API passent par le paquet openfoodfacts-dart.

## Comment c'est branché
```mermaid
flowchart TD
  smooth["packages/smooth_app"] --> scanner["packages/scanner"]
  smooth --> store["packages/app_store"]
  ci["ci/pub_get.sh"] --> smooth
  crowdin["crowdin.yml"] --> smooth
  fvm[".fvmrc"] --> smooth
  release["release-please-config.json"] --> lane["fastlane/metadata"]
```

## Essayer
```bash
fvm install 3.47.9
fvm use 3.47.9
flutter pub get .
flutter run -t lib/entrypoints/dev/main_dev.dart
```
Les deux dernières se lancent dans `packages/smooth_app`.

## Coût et pièges
Gratuit à l'usage (Play Store, F-Droid, App Store). La compilation demande Flutter 3.47.9.
Un conflit de dépendance caméra peut imposer `flutter pub cache clean`.

## Ce que ce n'est pas
Ce n'est pas la base de données : celle-ci est un service distinct.
Le bureau (Linux, macOS, Windows) ne sert qu'au développement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Le code Flutter ne te concerne guère, mais le projet mérite un oeil car il alimente une base alimentaire ouverte exploitable en analyse de données.

