---
schema: 1
depot: AssetRipper/AssetRipper
source_readme_sha: 0b6a48327f30e923
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# AssetRipper/AssetRipper

> **Analyseur de fichiers de jeux Unity, pour développeurs qui inspectent ou convertissent leurs ressources.**

## Le problème
Un jeu compilé ne dit pas quelles ressources inutiles il embarque ni quelles références sont cassées.
Retrouver ses propres ressources au format Unity est laborieux.

## Ce que ça fait vraiment
Charge les fichiers d'un jeu (Unity 3.5.0 à 6000.4), reconstruit les objets sérialisés et les exporte.
Sort modèles, textures, audio, scripts ou un projet Unity.
Repère dépendances embarquées par erreur et code non élagué.

## Comment c'est branché
```mermaid
flowchart TD
  FS["LocalFileSystem.cs"] --> SR["SchemeReader.cs"]
  SR --> SF["SerializedFile.cs"]
  SF --> COL["AssetCollection.cs"]
  COL --> GB["GameBundle.cs"]
  GB --> EXP["ExportHandler.cs"]
  GB --> PRIM["PrimaryContentExporter.cs"]
  GB --> DEP["DependenceGrapher"]
```

## Essayer
Aucune commande documentée dans le README : télécharger une version publiée.

## Coût et pièges
Gratuit ; l'édition Premium demande un abonnement à 10 dollars.
La qualité varie selon la version d'Unity, et extraire les ressources d'un jeu tiers peut violer ses droits.

## Ce que ce n'est pas
Pas un produit d'Unity.
Le README ne promet pas une reconstitution fidèle du projet d'origine.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : outil de développement de jeux, sans apport pour la data ou le MLOps hors constitution d'un jeu d'images dont tu as les droits.

