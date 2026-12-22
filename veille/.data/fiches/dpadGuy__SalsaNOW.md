---
schema: 1
depot: dpadGuy/SalsaNOW
source_readme_sha: 30304a6e7970765e
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, matière insuffisante, mainteneur unique]
verdict: ignorer
---

# dpadGuy/SalsaNOW

> **Application Windows en C# qui prépare un environnement de jeu en nuage.**

## Le problème
Préparer à chaque session un poste de jeu distant est répétitif.
Le README ne le formule pas.

## Ce que ça fait vraiment
D'après le code : `Program.cs` enchaîne installation d'applications, lancement de Steam et tâches de fond.
Le README ne contient que des liens.

## Comment c'est branché
```mermaid
flowchart TD
  P["publish.bat"] --> S["SalsaNOW.sln"]
  S --> PR["Program.cs"]
  PR --> SE["SalsaSettings.cs"]
  PR --> I["AppInstaller"]
  PR --> ST["SalsaSteamLauncher"]
  PR --> B["BackgroundTasks"]
```

## Essayer
Aucune commande documentée ; un exécutable de mise à jour est proposé sur un site externe.

## Coût et pièges
Peut dépendre de logiciels propriétaires fermés, et l'exécutable vient d'un domaine externe : méfiance.
Vérifier que les conditions de ton service de jeu autorisent son usage.

## Ce que ce n'est pas
Pas un service de jeu en nuage.
Les pull requests sont désactivées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : sans rapport avec la donnée, et trop peu documenté pour exécuter un binaire en confiance.

