---
schema: 1
depot: flutter-ml/google_ml_kit_flutter
source_readme_sha: 9093204938fb10e2
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# flutter-ml/google_ml_kit_flutter

> **Des plugins Flutter exposant Google ML Kit sur l'appareil, pour développeurs mobiles.**

## Le problème
ML Kit n'existe qu'en natif Android et iOS.
Sans pont, une app Flutter doit écrire elle-même le code de chaque plateforme.

## Ce que ça fait vraiment
Un plugin par fonction : codes-barres, visages, texte, pose, traduction, encre numérique, etc.
Les appels passent par des platform channels, aucun calcul n'a lieu en Dart.
Ajoute des API GenAI (résumé, réécriture) réservées aux Android avec AICore.
Les types partagés vivent dans `google_mlkit_commons`.

## Comment c'est branché
```mermaid
flowchart TD
  EX["packages/example"] --> TEXT["google_mlkit_text_recognition"]
  EX --> INK["google_mlkit_digital_ink_recognition"]
  TEXT --> COM["google_mlkit_commons"]
  INK --> COM
  ENT["google_mlkit_entity_extraction"] --> COM
  PUB["scripts/publish.sh"] --> TEXT
```

## Essayer
Aucune commande documentée. Les plugins s'ajoutent au `pubspec.yaml` depuis pub.dev ; une app d'exemple est dans `packages/example`.

## Coût et pièges
Demande Flutter, Xcode 15.3+ avec iOS 15 minimum, ou Android SDK 21 à 26 selon le plugin.
Sur iOS, drapeaux d'éditeur et bundles de modèles à ajouter à la main.

## Ce que ce n'est pas
Ce n'est pas un produit Google, et ni le web ni le bureau ne sont pris en charge.
Plusieurs API sont en bêta ou alpha, et certaines sont Android seulement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors app mobile Flutter, car ce pont n'apporte rien à un pipeline data ou serveur.

