---
schema: 1
depot: odtheking/OdinFabric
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

# odtheking/OdinFabric

> **Mod Fabric dont le README ne décrit ni la fonction ni le public.**

## Le problème
Non documenté.
Le README se limite au nom du projet.

## Ce que ça fait vraiment
Mod Fabric construit avec Gradle en Kotlin DSL.
Le code est dans `src/main`, non détaillé.
`jitpack.yml` sert à la distribution ; l'arborescence est identique à celle d'odtheking/Odin.

## Comment c'est branché
```mermaid
flowchart TD
  GW["gradlew"] --> WR["gradle/wrapper"]
  WR --> BG["build.gradle.kts"]
  ST["settings.gradle.kts"] --> BG
  GP["gradle.properties"] --> BG
  BG --> SRC["src/main"]
  BG --> JP["jitpack.yml"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Il faut Java et Minecraft avec Fabric. Le comportement du mod n'est pas vérifiable d'après la fiche.

## Ce que ce n'est pas
Ce n'est pas un projet documenté.
Son usage ne peut pas être déduit sans lire le code.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : aucune description et sujet lié au jeu.

