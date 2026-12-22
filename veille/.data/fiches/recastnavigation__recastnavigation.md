---
schema: 1
depot: recastnavigation/recastnavigation
source_readme_sha: 3e36443648f6f888
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# recastnavigation/recastnavigation

> **Génération de maillages de navigation et recherche de chemins pour les jeux, en C++.**

## Le problème
Faire circuler des personnages dans un niveau 3D demande un maillage navigable, long à construire à la main.

## Ce que ça fait vraiment
Recast voxélise la géométrie, filtre les zones impraticables et produit le navmesh. Detour calcule les chemins, DetourCrowd gère les foules, DetourTileCache le chargement par tuiles. Sans dépendance, avec une démo.

## Comment c'est branché
```mermaid
flowchart TD
  rast["RecastRasterization.cpp"] --> reg["RecastRegion.cpp"]
  reg --> mesh["RecastMesh.cpp"]
  mesh --> nav["DetourNavMesh.cpp"]
  nav --> query["DetourNavMeshQuery.cpp"]
  query --> crowd["DetourCrowd.cpp"]
  demo["RecastDemo main.cpp"] --> rast
```

## Essayer
Aucune commande dans le README : voir BuildingAndIntegrating.md et Sample_SoloMesh.cpp.

## Coût et pièges
Compilateur C++98 suffisant pour Recast et Detour. Licence Zlib. L'intégration au moteur reste à écrire.

## Ce que ce n'est pas
Pas un moteur de jeu ni une IA de comportement : uniquement la navigation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf simulation d'agents en environnement 3D, où il fournirait la planification de chemins.

