---
schema: 1
depot: GTNewHorizons/GT5-Unofficial
source_readme_sha: 84fa23b12d30dd71
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# GTNewHorizons/GT5-Unofficial

> **Mod Minecraft GregTech 5 modifié pour le pack GT New Horizons.**

## Le problème
Le GT5 d'origine n'est plus maintenu et manque de contenu de fin de partie pour ce pack.

## Ce que ça fait vraiment
Version décompilée et fortement modifiée de GT5.07.07, qui étend la fin de jeu.
Inclut des mixins, des tests et un format de durée pour le jukebox.

## Comment c'est branché
```mermaid
flowchart TD
  B["build.gradle.kts"] --> D["dependencies.gradle"]
  B --> M["src/main - mod"]
  X["src/mixin"] --> M
  T["src/test"] --> M
  F["src/functionalTest"] --> M
```

## Essayer
```bash
git clone --depth 3 https://github.com/GTNewHorizons/GT5-Unofficial.git GT5-Unofficial
./gradlew build
```

## Coût et pièges
Gratuit (LGPL-3.0). Besoin de Java et de Minecraft Forge ; IndustrialCraft2 experimental obligatoire.
Certaines versions de Forge (1428-1480) cassent le multijoueur ; 1614 est recommandé.

## Ce que ce n'est pas
Pas un mod générique autonome : il est pensé pour le pack GTNH.
Les bugs se signalent sur le dépôt principal GTNH.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : modding de jeu, sans rapport avec ton travail.

