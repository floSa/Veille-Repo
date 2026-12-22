---
schema: 1
depot: Escartem/AnimeStudio
source_readme_sha: d4887b23517fd171
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# Escartem/AnimeStudio

> **Extracteur de ressources Unity** avec interface et ligne de commande, pour les moddeurs.

## Le problème
Les bundles de certains jeux Unity sont chiffrés, et les outils génériques ne les lisent pas.

## Ce que ça fait vraiment
Ouvre des bundles, prévisualise et exporte textures, maillages, animations, audio et shaders.
Gère des dizaines de jeux avec leur déchiffrement propre.
Cartographie une installation entière et compare deux versions.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["AnimeStudio.GUI"] --> CORE["AnimeStudio lecture"]
  CLI["AnimeStudio.CLI"] --> CORE
  CORE --> UTIL["AnimeStudio.Utility"]
  CORE --> PINV["AnimeStudio.PInvoke"]
  PINV --> LIBS["AnimeStudio.Libraries DLL"]
  UTIL --> FBX["AnimeStudio.FBXWrapper"]
```

## Essayer
```bash
AnimeStudio.CLI.exe <input> <output> --game GI --types Texture2D,Sprite --export_type convert
```

## Coût et pièges
Windows x64 avec le runtime .NET Desktop. FMOD est limité à l'usage non commercial.
Choisir le mauvais jeu fait échouer le chargement.

## Ce que ce n'est pas
Ce n'est pas une autorisation de réutiliser les ressources extraites, qui restent celles des éditeurs.

## Alternatives
Aucune citée comme remplaçante ; le projet descend de Studio de Razmoth et d'AssetStudio de Perfare.

## Pour toi
À ignorer, car extraire des assets de jeux chiffrés pose des questions de droits et ne sert aucun besoin data.

