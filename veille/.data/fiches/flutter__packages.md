---
schema: 1
depot: flutter/packages
source_readme_sha: 673e92e7f4912d16
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# flutter/packages

> **Paquets officiels** de l'équipe Flutter, pour développeurs d'applications multiplateformes.

## Le problème
Caméra, fichiers, cartes ou navigateur intégré demandent du code natif différent sur chaque plateforme.

## Ce que ça fait vraiment
Rassemble les sources de paquets publiés sur pub : `camera`, `go_router`, `video_player`, `webview_flutter`, `shared_preferences` et d'autres.
Chaque paquet relie Flutter aux API natives Android, iOS ou Windows et renvoie résultats et événements.
Les issues se déposent dans le dépôt Flutter principal.

## Comment c'est branché
```mermaid
flowchart TD
  app["Application Flutter"] --> cam["packages/camera"]
  app --> maps["packages/google_maps_flutter"]
  app --> file["packages/file_selector"]
  app --> web["packages/webview_flutter"]
  cam --> java["CameraPlugin.java"]
  cam --> swift["CameraPlugin.swift"]
```

## Essayer
Aucune commande documentée : le README renvoie au dossier `packages` et à pub.

## Coût et pièges
Gratuit, BSD-3-Clause. La carte Google et la publicité s'appuient sur des services Google avec leurs propres conditions.

## Ce que ce n'est pas
Ce n'est pas le framework Flutter, qui vit dans un autre dépôt.
Ce n'est pas un catalogue des paquets tiers.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu développes une application Flutter.

