---
schema: 1
depot: BepInEx/BepInEx
source_readme_sha: 44bc6ec2dbb0b419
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

# BepInEx/BepInEx

> **Cadre de greffons pour modder les jeux Unity et .NET, destiné aux moddeurs.**

## Le problème
Modifier un jeu compilé oblige à patcher ses binaires à la main, avec conflits entre mods.
Chaque jeu repart de zéro.

## Ce que ça fait vraiment
Démarre avant le jeu, patche les assemblies, découvre les greffons, résout leurs dépendances et les initialise.
Offre configuration et journalisation communes.
Couvre Unity Mono, IL2CPP et .NET (XNA, MonoGame) ; seul Unity Mono a des versions stables.

## Comment c'est branché
```mermaid
flowchart TD
  DOOR["Unity Doorstop"] --> PRE["UnityPreloader.cs"]
  PRE --> PATCH["AssemblyPatcher.cs"]
  PRE --> CHAIN["BaseChainloader.cs"]
  CHAIN --> PLUG["IPlugin.cs"]
  PLUG --> CFG["ConfigFile.cs"]
  PLUG --> LOG["Logger.cs"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux guides d'installation externes.

## Coût et pièges
IL2CPP n'est pas pris en charge sous macOS ni sur ARM.
Modder un jeu peut violer ses conditions d'utilisation.

## Ce que ce n'est pas
Pas un mod ni un gestionnaire de mods.
BepInEx 6 n'est disponible qu'en versions « bleeding edge ».

## Alternatives
Aucune présentée comme concurrente : MelonLoader, IPA ou uMod apparaissent comme chargeurs de greffons compatibles.

## Pour toi
À ignorer pour la data et le MLOps ; à retenir seulement pour brancher un agent d'IA dans un jeu Unity.

