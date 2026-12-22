---
schema: 1
depot: flutter/flutter
source_readme_sha: 4bc9b330ef1c690f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# flutter/flutter

> **SDK de Google** pour créer des applications mobiles, web et bureau depuis une seule base de code.

## Le problème
Maintenir une application distincte pour iOS, Android, web et bureau multiplie le code, les équipes et les écarts d'interface.

## Ce que ça fait vraiment
On écrit en Dart avec une bibliothèque de widgets, et un moteur dessine chaque pixel via Skia ou Impeller.
La compilation vise ARM et x64 natifs, JavaScript et WebAssembly.
Le rechargement à chaud conserve l'état ; le code natif s'appelle par FFI ou canaux de plateforme.

## Comment c'est branché
```mermaid
flowchart TD
  dev(("App Developer")) --> app["Flutter App"]
  app --> widgets["Widgets"]
  widgets --> engine["engine.h"]
  engine --> raster["rasterizer.h"]
  engine --> embedder["embedder.h"]
  engine --> target(("Target Device"))
```

## Essayer
```bash
flutter upgrade
```
Le README renvoie au site pour l'installation.

## Coût et pièges
Gratuit, mais l'outil télécharge le SDK Dart depuis les serveurs de Google et son usage vaut acceptation des conditions Google. Plus de 13 000 issues ouvertes.

## Ce que ce n'est pas
Pas un outil pour interfaces de données en Python : il faut apprendre Dart. Les widgets sont dessinés par Flutter, pas repris des composants natifs du système.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À connaître si un modèle doit être embarqué dans une application mobile ; pour une démo ou un tableau de bord data, l'apprentissage de Dart coûte trop cher.

