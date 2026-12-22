---
schema: 1
depot: colmap/colmap
source_readme_sha: 98023da1a00b0977
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# colmap/colmap

> **Pipeline de reconstruction 3D à partir d'images, pour chercheurs et ingénieurs en vision.**

## Le problème
Retrouver les poses de caméra et la géométrie d'une scène depuis des photos est complexe à assembler.

## Ce que ça fait vraiment
Extrait et apparie des points, les stocke en base, puis reconstruit poses et nuage épars (SfM incrémental, global ou hiérarchique). L'étage dense produit cartes de profondeur, fusion et maillage. Interfaces graphique, ligne de commande et Python.

## Comment c'est branché
```mermaid
flowchart TD
  EXT["feature_extraction.cc"] --> DB["database_sqlite.cc"]
  MAT["feature_matching.cc"] --> DB
  DB --> SFM["incremental_pipeline.cc"]
  SFM --> UND["undistorters.cc"]
  UND --> PM["patch_match.cc"]
  PM --> FU["fusion.cc"]
  FU --> MESH["poisson_meshing.cc"]
```

## Essayer
```bash
conda install colmap
```

## Coût et pièges
Gratuit. Roues CUDA disponibles (`pycolmap-cuda12`), AMD via compilation. Les dépendances tierces ont leurs propres licences.

## Ce que ce n'est pas
Pas un service de photogrammétrie clé en main ni un modèle neuronal. La qualité dépend des images fournies.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Référence pour préparer des poses de caméra avant tout travail de reconstruction 3D ou de rendu neuronal.

