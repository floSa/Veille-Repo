---
schema: 1
depot: flutter/website
source_readme_sha: fe28e7d242ad547f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# flutter/website

> Sources des sites de documentation et de présentation de Flutter, pour les contributeurs.

## Le problème
La documentation d'un framework doit rester juste, avec des exemples de code qui correspondent aux sources.

## Ce que ça fait vraiment
Il génère docs.flutter.dev et flutter.dev avec Jaspr, hébergés sur Firebase.
L'outil `dash_site` sert, construit et vérifie les sites.
Les extraits de code sont synchronisés depuis des fichiers Dart.

## Comment c'est branché
```mermaid
flowchart TD
  ex["examples/"] --> exc["packages/excerpter"]
  exc --> docs["sites/docs"]
  tool["tool/dash_site"] --> docs
  tool --> www["sites/www"]
  docs --> dep["cloud_build/deploy.yaml"]
  www --> dep
```

## Essayer
```bash
git clone https://github.com/flutter/website.git
dart pub get
dart run dash_site serve
```

## Coût et pièges
Il faut la dernière version stable de Flutter ; la vérification des liens demande la CLI Firebase.

## Ce que ce n'est pas
Pas le framework Flutter ni sa documentation d'API, qui vit dans `flutter/flutter`.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer ; seule la synchronisation d'extraits de code testables mérite un coup d'oeil pour ta propre documentation.

