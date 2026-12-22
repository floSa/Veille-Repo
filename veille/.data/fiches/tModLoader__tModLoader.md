---
schema: 1
depot: tModLoader/tModLoader
source_readme_sha: f8acbd9edccabcc3
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# tModLoader/tModLoader

> **Chargeur de mods pour Terraria** avec API, destiné aux joueurs, créateurs de mods et contributeurs.

## Le problème
Sans lui, modifier Terraria suppose de retoucher le jeu soi-même, sans API commune entre mods.

## Ce que ça fait vraiment
D'après l'architecture, il applique des patchs au jeu, expose des hooks et une API de mods, avec un mod d'exemple, des outils de build et un outil de portage. Le README renvoie vers Steam et le Discord.

## Comment c'est branché
Schéma simplifié d'après le diagramme.
```mermaid
flowchart TD
  setup["Setup (CLI/GUI)"] --> ex["ExampleMod"]
  build["tModBuildTasks"] --> ex
  ex --> core["Core Engine"]
  targets["tModLoader.targets"] --> core
  core --> game["Terraria"]
  test["Test Projects"] --> core
```

## Essayer
Aucune commande documentée dans le README ; l'installation passe par Steam.

## Coût et pièges
Gratuit, mais il faut posséder Terraria. Le support passe par Discord, avec création de compte.

## Ce que ce n'est pas
Pas un jeu autonome ni un moteur généraliste. Le README ne détaille ni l'API ni la compilation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : c'est du modding de jeu, sans apport pour la data ou l'IA.

