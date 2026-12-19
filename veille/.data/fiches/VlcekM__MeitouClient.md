---
schema: 1
depot: VlcekM/MeitouClient
source_readme_sha: 89a74d519a25353c
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# VlcekM/MeitouClient

> Réimplémentation C#/.NET 11 du jeu Kenshi, qui charge contenu, mods et sauvegardes d'origine.

## Le problème
Le moteur d'origine de Kenshi est figé ; rejouer et moder le jeu sur d'autres plateformes est limité.

## Ce que ça fait vraiment
Un moteur de jeu réécrit en C#. Il exige une copie légale installée de Kenshi : aucun asset n'est livré. Il vise la compatibilité avec les mods du Forgotten Construction Set et propose une API de modding C#. Un lanceur dédié installe et met à jour le jeu, sur Windows, Linux et macOS.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["Meitou Launcher"] --> B["MeitouClient"]
  C["Copie légale de Kenshi"] --> B
  D["Mods FCS"] --> B
  B --> E["src/Meitou.Game"]
```

## Essayer
```bash
dotnet build -c Release
dotnet test -c Release --filter "Category!=Slow&Category!=Bench"
dotnet run -c Release --project src/Meitou.Game
```

## Coût et pièges
Gratuit, mais il faut posséder Kenshi. Compilation : SDK .NET 11 requis (hors liste des prérequis). Tests lents : assets, GPU, machine au calme.

## Ce que ce n'est pas
Ce n'est pas un jeu autonome : sans le jeu d'origine, rien ne démarre. Projet jeune (créé en octobre 2026), interfaces non stabilisées.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : un jeu en C# sans rapport avec la data ou l'IA, et encore expérimental.

