---
schema: 1
depot: nesrak1/UABEA
source_readme_sha: 59ee952fbf066692
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nesrak1/UABEA

> **Éditeur** de bundles et fichiers sérialisés Unity, pour le modding et la recherche.

## Le problème
Les assets d'un jeu Unity sont enfermés dans des formats binaires difficiles à lire et modifier.

## Ce que ça fait vraiment
Lit et écrit les Asset Bundles et fichiers sérialisés, sous Windows et Linux.
Des plugins traitent textures, audio, polices et textes.
Une version UABEANext, avec fenêtres ancrables et plusieurs bundles, est en cours.

## Comment c'est branché
```mermaid
flowchart TD
  PRG["Program.cs"] --> MW["MainWindow.axaml.cs"]
  MW --> WS["AssetWorkspace.cs"]
  WS --> LIB["AssetsTools.NET.dll"]
  MW --> PM["PluginManager.cs"]
  PM --> TP["TexturePlugin"]
  TP --> TTW["textoolwrap.cpp"]
  PM --> TA["TextAssetPlugin"]
```

## Essayer
Aucune commande documentée ; télécharger un build nocturne ou la dernière version depuis les liens du README.

## Coût et pièges
Gratuit, MIT. Pour les bundles Addressables, il faut neutraliser les contrôles CRC avec l'outil indiqué et remplacer `catalog.json`.
Respecter les conditions d'usage des jeux modifiés.

## Ce que ce n'est pas
Pas d'abord un extracteur : l'auteur renvoie vers d'autres outils pour cela.
Pas un moteur ni un éditeur de jeu.

## Alternatives
- nesrak1/UABEANext : la nouvelle version, encore en chantier.
- AssetRipper : pour seulement extraire des assets.
- AssetStudio : idem, pour l'extraction.

## Pour toi
À ignorer : outil de modding Unity, sans intérêt data / IA sauf pour extraire un jeu de données d'assets.

