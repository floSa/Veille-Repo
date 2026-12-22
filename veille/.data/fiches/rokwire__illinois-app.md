---
schema: 1
depot: rokwire/illinois-app
source_readme_sha: e1839a77ff86b1cd
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# rokwire/illinois-app

> **Application mobile officielle** de l'université d'Illinois, bâtie sur la plateforme Rokwire avec Flutter.

## Le problème
Un campus veut réunir ses services dans une seule application iOS et Android.
Sans base commune, chaque service se développe et se publie à part.

## Ce que ça fait vraiment
Trois points d'entrée (dev, prod, test) convergent vers `mainImpl.dart`, qui monte les écrans de `lib/ui`.
Ces écrans s'appuient sur les services et modèles Dart.
La configuration est chiffrée en AES128 et déchiffrée depuis les assets.

## Comment c'est branché
```mermaid
flowchart TD
  MD["lib/mainDev.dart"] --> MI["lib/mainImpl.dart"]
  MP["lib/mainProd.dart"] --> MI
  MI --> UI["lib/ui"]
  UI --> SVC["lib/service"]
  SVC --> MOD["lib/model"]
  SCR["scripts/build.sh"] --> AND["android/app"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/rokwire/illinois-app.git
sh ./scripts/prebuild_illinois.sh
flutter build apk --no-tree-shake-icons --flavor IllinoisDev -t lib/mainDev.dart
```

## Coût et pièges
Flutter 3.44.4, Android Studio et Xcode requis, plus des fichiers privés (clés, Firebase, Google Maps) que le dépôt ne fournit pas.
Les dépôts `plugin` et `libs` sont à cloner s'ils manquent.

## Ce que ce n'est pas
Pas un modèle d'application de campus prêt à rebrander : les services Rokwire et les secrets sont propres à l'université.
La documentation listée date de la version 3.2.

## Alternatives
Non documenté.

## Pour toi
À ignorer pour un profil data ou MLOps : application métier d'un campus, sans brique réutilisable pour l'IA.

