---
schema: 1
depot: IrisShaders/Iris
source_readme_sha: 73339c9682cea991
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [GPU]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# IrisShaders/Iris

> Mod de shaders pour Minecraft, compatible avec les packs OptiFine, pour les joueurs.

## Le problème
OptiFine a une licence restrictive et cohabite mal avec d'autres mods, dont Sodium. ShadersMod n'est plus mis à jour depuis la version 1.12.

## Ce que ça fait vraiment
Il charge les packs de shaders existants sur les versions récentes du jeu, avec Sodium pour les performances. La logique est commune, avec des adaptateurs pour Fabric et NeoForge. Des fonctions nouvelles sont prévues pour les auteurs de shaders. Certains packs ne sont pas pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  ST["settings.gradle.kts"] --> BG["build.gradle.kts"]
  BG --> CS["common/src"]
  FB["fabric/src"] --> CS
  NF["neoforge/src"] --> CS
  CS --> DH["DHApi.jar"]
```

## Essayer
Aucune commande documentée : le README renvoie au site pour le téléchargement et à la documentation développeur.

## Coût et pièges
Gratuit, mais il faut Minecraft et une carte graphique. Le nombre d'issues ouvertes est élevé.

## Ce que ce n'est pas
Ce n'est pas un pack de shaders. La parité avec OptiFine reste incomplète.

## Alternatives
- Canvas : autre mod de shaders, avec son propre format de packs.

## Pour toi
À ignorer : mod de jeu, sans rapport avec la donnée ou l'apprentissage automatique.

