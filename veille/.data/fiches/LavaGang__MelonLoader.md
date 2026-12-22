---
schema: 1
depot: LavaGang/MelonLoader
source_readme_sha: 9f498724b83a7cac
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# LavaGang/MelonLoader

> **Chargeur de mods pour jeux Unity**, en Mono et IL2CPP, pour joueurs et créateurs de mods.

## Le problème
Les jeux Unity ne prévoient pas de charger du code tiers.

## Ce que ça fait vraiment
Une DLL proxy (`version.dll`) charge le loader au démarrage du jeu sous Windows.
Il charge les dossiers `Plugins` et `Mods` et écrit des journaux.
La configuration est dans `UserData/Loader.cfg`.
Linux est géré via Wine, Proton ou natif ; Android est en cours.

## Comment c'est branché
Schéma simplifié d'après le diagramme fourni.
```mermaid
flowchart TD
  EXE["Game EXE"] --> PRX["version.dll"]
  PRX --> BOOT["Native Bootstrap"]
  BOOT --> MONO["MonoHandler"]
  BOOT --> IL2["Il2CppHandler"]
  MONO --> CORE["MelonLoader Core.cs"]
  IL2 --> CORE
  CORE --> MODS["Plugins et Mods"]
```

## Essayer
Aucune commande : télécharger l'archive des Releases et l'extraire dans le dossier du jeu.

## Coût et pièges
Gratuit, Apache-2.0. Les jeux IL2CPP demandent le runtime .NET 6.0.
Les mods exécutent du code arbitraire ; vérifier les conditions d'usage du jeu.

## Ce que ce n'est pas
Pas affilié à Unity. Ne fournit aucun mod.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : modding de jeux vidéo, hors de ton périmètre.

