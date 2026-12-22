---
schema: 1
depot: fleaflet/flutter_map
source_readme_sha: 6be1bed0dc0343c9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# fleaflet/flutter_map

> **Client cartographique** écrit en Dart pur pour applications Flutter multiplateformes.

## Le problème
Afficher une carte dans une app Flutter sans dépendre d'un fournisseur unique.

## Ce que ça fait vraiment
API publique exportée par `lib/flutter_map.dart`.
Couches, géométrie et systèmes de coordonnées, couverts par des tests et un benchmark.
Application d'exemple multiplateforme.
Sans lien imposé avec un fournisseur de tuiles.

## Comment c'est branché
```mermaid
flowchart TD
  ex["example/lib/main.dart"] --> fm["lib/flutter_map.dart"]
  ps["pubspec.yaml"] --> fm
  fm --> ls["lib/src"]
  tl["test/layer"] --> ls
  tg["test/geo"] --> ls
  bm["benchmark/crs.dart"] --> ls
```

## Essayer
```bash
# Aucune commande documentée : voir la documentation et pub.dev.
```

## Coût et pièges
Bibliothèque BSD-3 gratuite ; les tuiles viennent d'un serveur que tu choisis, avec ses conditions et parfois sa facture.

## Ce que ce n'est pas
Pas un fournisseur de cartes ni de géocodage.
Pas utilisable hors Flutter.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller seulement si tu dois livrer une app mobile affichant des données géographiques ; pour de l'analyse en Python, inutile.

