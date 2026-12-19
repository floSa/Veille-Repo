---
schema: 1
depot: JetBrains/kotlin
source_readme_sha: d32681582c1ce281
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# JetBrains/kotlin

> Dépôt du compilateur et de l'outillage du langage Kotlin, pour ceux qui contribuent au langage lui-même.

## Le problème
Un langage multiplateforme a besoin d'un compilateur et d'une chaîne d'analyse partagés entre JVM, JS, Wasm et natif.

## Ce que ça fait vraiment
Contient le compilateur Kotlin, l'analyse FIR utilisée par les IDE, la compilation incrémentale et la bibliothèque standard. Le README décrit surtout comment construire le dépôt avec Gradle, vérifier les dépendances et publier des artefacts, pas comment utiliser Kotlin.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["CLI pipeline"] --> JVM["JVM frontend"]
  CLI --> JS["JS frontend"]
  CLI --> MD["Metadata frontend"]
  JVM --> F2I["FIR to IR"]
  F2I --> WASM["Wasm output"]
  INC["Lookup storage : LookupStorage.kt"] --> CLI
```

## Essayer
```bash
./gradlew
./gradlew dist
./gradlew coreLibsTest
```

## Coût et pièges
Gradle télécharge des dépendances volumineuses (`intellij-core`, `idea-full`) et provisionne des JDK Eclipse Adoptium. La licence n'est pas déclarée au catalogue (le README ne la cite pas).

## Ce que ce n'est pas
Pas un outil à installer pour écrire du Kotlin : c'est le code source du compilateur. Le guide d'usage est sur le site Kotlin.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer ce dépôt : sauf contribution au compilateur, tu utilises Kotlin via ses distributions, pas en le compilant.

