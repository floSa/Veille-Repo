---
schema: 1
depot: organicmaps/organicmaps
source_readme_sha: 66c3076f0170bbb0
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# organicmaps/organicmaps

> **Cartes et GPS hors ligne** sans traçage, pour randonneurs, cyclistes et conducteurs.

## Le problème
Les applications de cartes dominantes exigent du réseau et collectent les déplacements.

## Ce que ça fait vraiment
On télécharge des régions OpenStreetMap, puis on recherche et on calcule des itinéraires sans connexion.
La navigation guide à pied, à vélo et en voiture, avec courbes de niveau et transports.
Signets et traces s'importent et s'exportent en KML, KMZ, GPX ou GeoJSON.

## Comment c'est branché
```mermaid
flowchart TD
  APP["MwmActivity.java"] --> FW["Framework.java"]
  APP --> SJ["SearchEngine.java"]
  SJ --> SC["libs/search/engine.cpp"]
  SC --> MD["libs/storage/storage.cpp"]
  FW --> RT["directions_engine.cpp"]
  RT --> MD
```

## Essayer
Aucune commande documentée : installer depuis les boutiques d'applications ou les bêtas.

## Coût et pièges
Gratuit, financé par dons ; le README signale un financement insuffisant.
Les forks doivent mentionner le projet de façon visible.

## Ce que ce n'est pas
Pas un service avec trafic en temps réel.
Ce n'est pas une API de géocodage pour serveur.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Surveiller : bonne référence de traitement géographique embarqué, mais pas un outil data ou MLOps.

