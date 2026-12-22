---
schema: 1
depot: neoforged/NeoForge
source_readme_sha: f4cb0e5996f585cd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# neoforged/NeoForge

> **API** de modding pour Minecraft, destinée aux joueurs et aux auteurs de mods.

## Le problème
Minecraft n'offre pas à lui seul les points d'accroche nécessaires aux mods poussés.
Sans couche commune, les mods se marchent dessus.

## Ce que ça fait vraiment
Fournit une API de modding installée dans le lanceur officiel via un installateur.
D'après le code, des correctifs modifient le jeu, complétés par des sources communes et côté client.
Un cadre de test et des mods d'essai valident l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
  BG["build.gradle"] --> PR["projects/neoforge"]
  PR --> PA["patches/net"]
  PA --> SM["src/main"]
  SM --> SC["src/client"]
  SM --> CM["coremods/src"]
  TS["tests/src"] --> SM
```

## Essayer
Aucune commande documentée. Télécharger l'installateur pour sa version de Minecraft, l'exécuter, puis choisir le profil créé.

## Coût et pièges
Gratuit, mais Minecraft est nécessaire. Java est requis pour jouer et développer des mods.
Chaque mod vise une version précise du jeu.

## Ce que ce n'est pas
Ni un mod ni un lanceur.
Le README renvoie à une documentation externe pour créer des mods.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : modding de jeu vidéo, hors du champ data, IA et MLOps.

