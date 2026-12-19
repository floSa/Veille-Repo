---
schema: 1
depot: phforner0/Xendroid-Plus
source_readme_sha: e50240b6dc9f6ce7
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# phforner0/Xendroid-Plus

> Émulateur Xbox 360 pour Android, dérivé de Xenia, pour téléphones et manettes.

## Le problème
Jouer à ses jeux Xbox 360 sur mobile demande un émulateur performant, avec une interface adaptée au tactile et aux manettes.

## Ce que ça fait vraiment
Application Android (ARM64, Vulkan, surtout Adreno/Turnip) qui émule la console. Elle applique des réglages par jeu, un JIT ARM64 et des mesures de performance sur un POCO F7. Elle ajoute bibliothèque, états sauvegardés, HUD, mise à l'échelle FSR/CAS et multijoueur Xbox Live ou System Link.

## Comment c'est branché
```mermaid
flowchart LR
    A["APK Xendroid+"] --> B["Noyau Xenia"]
    B --> C["JIT ARM64"]
    B --> D["GPU Vulkan : Turnip"]
    A --> E["Réglages par jeu"]
    A --> F["Multijoueur : Netplay ou P2P"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```bash
# Installer l'APK depuis la dernière release (Stable recommandée)
# Compiler depuis les sources (JDK 21, SDK et NDK Android)
./gradlew :app:assembleRelease
```

## Coût et pièges
Gratuit, mais il faut ses propres jeux dumpés et un appareil récent (Snapdragon 8 Gen 2 conseillé). La compatibilité varie : certains titres plantent ou affichent des défauts.

## Ce que ce n'est pas
Pas un outil fourni avec des jeux : aucun jeu ni firmware n'est distribué. Le projet est expérimental, 73 issues ouvertes.

## Alternatives
Xenia (base de l'émulation) et le projet XenDroid d'origine, tous deux cités dans les crédits.

## Pour toi
À ignorer : émulation de jeux sans rapport avec un travail data, IA ou MLOps.

