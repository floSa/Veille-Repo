---
schema: 1
depot: odtheking/Odin
source_readme_sha: 9d7568bbafcbc5bc
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [matière insuffisante]
verdict: ignorer
---

# odtheking/Odin

> **Mod Fabric sans description, au README limité à la mention OdinFabric.**

## Le problème
Non documenté.
Rien n'indique le besoin visé.

## Ce que ça fait vraiment
Mod compilé par Gradle en Kotlin DSL.
Tout le code est dans `src/main`, arborescence non fournie.
La publication passe par `jitpack.yml`.

## Comment c'est branché
```mermaid
flowchart TD
  GW["gradlew"] --> WR["gradle-wrapper.properties"]
  WR --> BG["build.gradle.kts"]
  ST["settings.gradle.kts"] --> BG
  GP["gradle.properties"] --> BG
  BG --> SRC["src/main"]
  BG --> JP["jitpack.yml"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut Java et Minecraft avec Fabric. Rien ne dit ce que le mod modifie.

## Ce que ce n'est pas
Ce n'est pas un projet évaluable d'après son README.
Il semble doublonner odtheking/OdinFabric.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : pas de matière et sujet hors périmètre.

