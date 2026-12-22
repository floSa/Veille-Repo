---
schema: 1
depot: Reloaded-Project/Reloaded-II
source_readme_sha: 4045781a3e99f905
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Reloaded-Project/Reloaded-II

> Chargeur et gestionnaire de mods C# par injection de DLL, pour jeux natifs.

## Le problème
Modder un jeu natif sans outil commun oblige à bricoler l'injection et la gestion des mods pour chaque titre.

## Ce que ça fait vraiment
Il injecte des mods dans des jeux x86 et x64 et les gère depuis une interface WPF, avec mises à jour intégrées. La logique est séparée de l'interface et couverte par des tests.

## Comment c'est branché
```mermaid
flowchart TD
  UI["Reloaded.Mod.Launcher"] --> LIB["Launcher.Lib"]
  LIB --> UPD["Loader.Update"]
  TST["Loader.Tests"] --> LIB
  PUB["Publish.Reloaded.Release.ps1"] --> UI
  DOC["docs + mkdocs.yml"] --> LIB
```

## Essayer
Aucune commande documentée dans le README ; voir son Quick Start Guide.

## Coût et pièges
Gratuit, GPL-3.0. L'injection de DLL peut déclencher un antivirus ou un anti-triche.

## Ce que ce n'est pas
Ce n'est pas une collection de mods, ni un outil fait pour les jeux en ligne protégés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : modding de jeux, hors du champ data et MLOps.

