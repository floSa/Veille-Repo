---
schema: 1
depot: Ahmed-Abousaif/Omnidroid
source_readme_sha: 80b5ff75b8d01603
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# Ahmed-Abousaif/Omnidroid

> **Émulateur Android multi-consoles basé sur Libretro, pensé pour manettes et consoles portables.**

## Le problème
Jouer à plusieurs consoles sur mobile oblige à jongler entre émulateurs.

## Ce que ça fait vraiment
Fork de Lemuroid annoncé pour 45 systèmes, avec cœurs téléchargés à la demande.
Moteur natif Vulkan et OpenGL, navigation à la manette.
Synchronise les sauvegardes, gère succès, retour arrière et codes de triche.

## Comment c'est branché
```mermaid
flowchart TD
  app["omnidroid-app"] --> shared["retrograde-app-shared"]
  meta["metadata-libretro-db"] --> shared
  shared --> util["retrograde-util"]
  app --> touch["omnidroid-touchinput"]
  app --> cons["modules ps3, vita, switch"]
  aar["libretrodroid"] --> app
```

## Essayer
```bash
./gradlew :omnidroid-app:compileFreeDynamicDebugKotlin
./gradlew :omnidroid-app:assembleFreeDynamicDebug
```

## Coût et pièges
Android 7 minimum ; certaines consoles exigent BIOS ou clés fournis par toi.
Compilation avec JDK 17, NDK et gros sous-modules.

## Ce que ce n'est pas
Aucun jeu ni BIOS fourni.
La synchronisation cloud est réservée à la version Play.

## Alternatives
- Lemuroid : le projet d'origine, plus sobre, dont Omnidroid importe les sauvegardes.

## Pour toi
À ignorer : loisir d'émulation, sans composant réutilisable pour tes travaux data ou IA.

