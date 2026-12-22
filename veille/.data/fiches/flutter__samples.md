---
schema: 1
depot: flutter/samples
source_readme_sha: 068bc60cf20eb351
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# flutter/samples

> **Collection d'exemples Flutter** illustrant les bonnes pratiques, pour développeurs mobiles et web.

## Le problème
La documentation seule ne montre pas comment assembler navigation, tests ou intégration native dans du vrai code.

## Ce que ça fait vraiment
Chaque dossier est une application exécutable indépendante : animations, formulaires, navigation, shaders, intégration dans des applications natives ou web, et `compass_app` en architecture MVVM avec serveur Dart.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> N["navigation_and_routing"]
  R --> A["add_to_app"]
  R --> P["platform_channels"]
  R --> C["compass_app"]
  C --> S["serveur compass"]
  CI["tool/"] --> C
```

## Essayer
Dans le dossier d'un exemple :
```bash
flutter run
```

## Coût et pièges
Gratuit, licence à vérifier. Il faut installer Flutter ; les exemples add-to-app ont des prérequis natifs, et dynamic_theme s'appuie sur l'API Gemini.

## Ce que ce n'est pas
Ni une application unique ni une bibliothèque à importer : des extraits pédagogiques.

## Alternatives
Non documenté.

## Pour toi
À ignorer sauf projet mobile Flutter, car rien n'y touche à la data ou au MLOps.

