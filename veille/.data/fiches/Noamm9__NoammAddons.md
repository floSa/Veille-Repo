---
schema: 1
depot: Noamm9/NoammAddons
source_readme_sha: ed62c932c981c38f
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# Noamm9/NoammAddons

> **Mod Fabric pour le SkyBlock de Minecraft, porté en version 26.3.**

## Le problème
Les joueurs de SkyBlock veulent des aides que le jeu ne propose pas.
Le README ne précise pas lesquelles.

## Ce que ça fait vraiment
Mod Kotlin configurable via la commande `/na`.
Stonecutter compile le même code pour plusieurs versions de Minecraft.

## Comment c'est branché
```mermaid
flowchart TD
  B["build.gradle.kts"] --> S["stonecutter.gradle.kts"]
  S --> V2["versions/26.2"]
  S --> V3["versions/26.3"]
  V3 --> M["src/main"]
  M --> T["src/test"]
```

## Essayer
Aucune commande documentée : déposer les `.jar` dans `.minecraft/mods`, puis lancer le profil Fabric.

## Coût et pièges
Gratuit (CC0-1.0). Besoin de Java, Fabric, Fabric API et Fabric Kotlin Language.

## Ce que ce n'est pas
Pas un outil de développement.
Les fonctions ne sont pas documentées, et leur conformité aux règles des serveurs non plus.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : mod de jeu, sans lien avec la donnée ou l'IA.

