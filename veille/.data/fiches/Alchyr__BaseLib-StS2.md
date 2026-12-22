---
schema: 1
depot: Alchyr/BaseLib-StS2
source_readme_sha: 98079dd6669fd5f3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante, mainteneur unique]
verdict: ignorer
---

# Alchyr/BaseLib-StS2

> **Mod de base** pour Slay the Spire 2, dont dépendent d'autres mods.

## Le problème
Chaque mod ajoutant cartes ou personnages devrait réécrire les mêmes patches du jeu.

## Ce que ça fait vraiment
Enregistre des patches Harmony et fournit des classes de base pour cartes, reliques et personnages, avec hooks, localisation et configuration.

## Comment c'est branché
```mermaid
flowchart TD
  BM["BaseLibMain.cs"] --> CFG["ModConfigRegistry.cs"]
  BM --> PC["Patches/Content"]
  BM --> PL["Patches/Localization"]
  PC --> AB["Abstracts"]
  PC --> HK["Hooks"]
```

## Essayer
Aucune commande documentée : copier `.dll`, `.pck` et `.json` dans `Slay the Spire 2/mods`.

## Coût et pièges
Gratuit ; il faut le jeu. Chemins à ajuster en tête du csproj pour compiler.

## Ce que ce n'est pas
Pas un mod de contenu à lui seul.

## Alternatives
- ModTemplate-StS2 : modèle cité pour démarrer un mod, complémentaire plutôt que remplaçant.

## Pour toi
Ignorer : modding de jeu, sans intérêt professionnel.

