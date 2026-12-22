---
schema: 1
depot: Grokitach/Stalker_GAMMA
source_readme_sha: 9f081a6209f0f4bd
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Grokitach/Stalker_GAMMA

> **Modpack de survie** pour le jeu gratuit STALKER Anomaly, destiné aux joueurs.

## Le problème
Assembler et mettre à jour à la main des centaines de mods compatibles est long et fragile.

## Ce que ça fait vraiment
Refond économie, soins, combat, IA et graphismes du jeu.
Télécharge chaque module depuis ModDB ou GitHub et l'installe via Mod Organizer 2.
Le code visible couvre surtout des shaders d'éclairage, d'effets et de HDR.

## Comment c'est branché
```mermaid
flowchart TD
  R(("Moteur Anomaly")) -.-> PBR["pbr_brdf.h"]
  R -.-> SS["effets screen-space"]
  R -.-> ACES["ACES.H"]
  ACES --> LMT["ACES_LMT.h"]
  R -.-> HDR["hdr10.h"]
  PBR --> SET["pbr_settings.h"]
```

## Essayer
Aucune commande documentée : suivre le guide du wiki ou le guide Discord.

## Coût et pièges
Gratuit ; le jeu de base Anomaly est autonome et gratuit. L'installation en un clic de GOG exige de posséder un des jeux originaux.

## Ce que ce n'est pas
Ce n'est pas un produit officiel de GSC Game World.
Ce n'est pas le jeu lui-même.

## Alternatives
Grokitach/Dragons-Dogamma : la même logique appliquée à Dragon's Dogma 2.

## Pour toi
À ignorer, car c'est un contenu de jeu sans rien à réutiliser en data ou IA.

