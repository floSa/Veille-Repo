---
schema: 1
depot: jipika/WaifuX
source_readme_sha: 9e36ade5f083b74a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# jipika/WaifuX

> **Application macOS** qui réunit fonds d'écran fixes, animés et vidéos d'anime, pour amateurs.

## Le problème
Trouver et poser des fonds d'écran animés sur Mac oblige à jongler entre plusieurs sites et outils.

## Ce que ça fait vraiment
Elle interroge Wallhaven, 4K Wall et MotionBGs, avec recherche, filtres et favoris.
Elle applique un fond fixe ou animé, écran par écran, et importe des dossiers locaux.
Un rendu expérimental des contenus Wallpaper Engine (scène, web) existe sur Apple Silicon.
Les sources d'anime sont configurées par l'utilisateur ; la synchronisation des favoris est en cours.

## Comment c'est branché
```mermaid
flowchart TD
  VW["Views"] --> VM["ViewModels"]
  VM --> SV["Services"]
  RU["Rules DataSourceRule"] --> SV
  SV --> BA["BackgroundAgent"]
  BA --> WE["WaifuXWallpaperExtension"]
  ST["SteamService"] --> WE
  WR["wallpaper-video-renderer.swift"] --> WE
  WE --> SS["WaifuXScreenSaver"]
```

## Essayer
```bash
brew tap jipika/waifux
brew install --cask waifux
```

## Coût et pièges
Gratuit, macOS 14 minimum. Autorisation à donner au premier lancement. Wallhaven peut être inaccessible depuis la Chine continentale, et le rendu Wallpaper Engine exige de posséder une licence.

## Ce que ce n'est pas
Pas un produit officiel Wallpaper Engine ni un hébergeur de contenus. Il ne transforme pas n'importe quel site en fond d'écran, et le rendu de scènes ne marche pas sur Intel.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Loisir personnel sur Mac, sans usage data ou IA : à ignorer dans une veille professionnelle.

