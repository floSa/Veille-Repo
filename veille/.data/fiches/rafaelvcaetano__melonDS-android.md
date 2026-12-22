---
schema: 1
depot: rafaelvcaetano/melonDS-android
source_readme_sha: ac25535dfd91a24c
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# rafaelvcaetano/melonDS-android

> **Portage Android** de l'émulateur melonDS pour consoles Nintendo DS et DSi.

## Le problème
Jouer à des jeux DS sur téléphone demande un émulateur adapté au tactile et aux frontends.

## Ce que ça fait vraiment
Une interface Kotlin autour du coeur natif C++, avec JIT et rendu en thread sur 64 bits.
Il s'intègre à des frontends tiers par intents et gère les succès RetroAchievements.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src : UI"] --> SCH["app/schemas"]
  CMK["CMakeLists.txt : coeur natif"] --> APP
  COM["common"] --> APP
  RCH["rcheevos-api"] --> APP
  MS["masterswitch"] --> APP
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/rafaelvcaetano/melonDS-android.git
./gradlew :app:assembleGitHubProdDebug
```

## Coût et pièges
Gratuit ; les ROMs sont à fournir légalement. La compilation demande SDK, NDK et CMake.
Les performances sont très faibles sur les appareils 32 bits.

## Ce que ce n'est pas
Ni multijoueur local ni carte SD DSi pour l'instant.
Ce n'est pas un projet officiel de melonDS pour toutes les plateformes, seulement le port Android.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer, car c'est de l'émulation de jeux sans lien avec la data ou l'IA.

