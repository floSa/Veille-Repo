---
schema: 1
depot: com-lihaoyi/mill
source_readme_sha: 5fb1cf2d048b9abf
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# com-lihaoyi/mill

> Outil de build pour Java, Scala et Kotlin, plus simple que Maven et Gradle, pour développeurs JVM.

## Le problème
Les builds JVM sont lents, verbeux et confus avec Maven ou Gradle.

## Ce que ça fait vraiment
Fichiers `build.mill.yaml` déclaratifs ; le README affirme des builds 3 à 7 fois plus rapides que Maven ou Gradle grâce au cache et au parallélisme. Un démon persistant résout et exécute les tâches. Modules pour Java, Scala et Kotlin, intégration IDE par BSP.

## Comment c'est branché
```mermaid
flowchart TD
  S["mill / mill.bat"] --> D["runner/daemon"]
  D --> R["core/resolve"]
  R --> E["core/exec"]
  E --> A["core/api"]
  J["libs/javalib"] --> A
  L["libs/scalalib, libs/kotlinlib"] --> J
```

## Essayer
```bash
./mill compile
./mill run --text hello
./mill test
```

## Coût et pièges
Gratuit, MIT. Un JDK est nécessaire, non détaillé dans le README. Plusieurs branches de maintenance en parallèle : vérifier la version visée (stable 1.4.1).

## Ce que ce n'est pas
Pas un outil Python ni data. Le chiffre « 3 à 7 fois plus rapide » est la comparaison de l'auteur.

## Alternatives
Maven et Gradle : le README les cite pour se comparer ; ils ont un écosystème plus large.

## Pour toi
À ignorer : outil de build JVM, utile seulement si tu bâtis des projets Scala ou Java (Spark par exemple).

