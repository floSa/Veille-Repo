---
schema: 1
depot: dart-lang/pana
source_readme_sha: 626fee29e2feaf55
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dart-lang/pana

> **Analyseur de paquets Dart** qui note leur qualité, utilisé par le site pub.dev.

## Le problème
Juger la qualité d'un paquet avant de l'adopter ou de le publier.

## Ce que ça fait vraiment
Appelle les exécutables du SDK Dart ou Flutter.
Note les conventions, la documentation, les plateformes, l'analyse statique et la fraîcheur des dépendances.
Détecte les licences à partir des données SPDX.

## Comment c'est branché
```mermaid
flowchart TD
  A["bin/pana.dart"] --> B["lib/pana.dart"]
  C["bin/batch.dart"] --> B
  B --> D["lib/src"]
  D --> E["lib/models.dart"]
  F["third_party/spdx"] --> G["license_detector_bin.dart"]
  G --> D
```

## Essayer
```bash
dart pub global activate pana
pana --hosted <published package name>
```

## Coût et pièges
Gratuit. Le SDK Dart (ou Flutter) est nécessaire.

## Ce que ce n'est pas
Ce n'est pas un audit de sécurité ni un outil pour d'autres langages que Dart.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu publies des paquets Dart.

