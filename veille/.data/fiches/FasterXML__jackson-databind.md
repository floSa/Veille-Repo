---
schema: 1
depot: FasterXML/jackson-databind
source_readme_sha: fe04dd9c0b784456
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# FasterXML/jackson-databind

> **Liaison entre objets Java et JSON**, avec modèle en arbre, pour développeurs JVM.

## Le problème
Lire et écrire du JSON à la main en Java, champ par champ, est verbeux et fragile.

## Ce que ça fait vraiment
`ObjectMapper` convertit JSON en objets et inversement, ou en arbre `JsonNode`, avec lecture en flux.
Des annotations règlent noms, champs ignorés, constructeurs et builders.
La version 3.1 sait collecter plusieurs erreurs de désérialisation d'un coup.

## Comment c'est branché
```mermaid
flowchart TD
  MV["mvnw"] --> POM["pom.xml"]
  POM --> MAIN["src/main"]
  TEST["src/test"] --> MAIN
  J21["src/test-jdk21"] --> MAIN
  MAIN --> DOC["docs/javadoc"]
  RN["release-notes/VERSION"] --> MAIN
```

## Essayer
Aucune commande documentée. La dépendance Maven est `tools.jackson.core:jackson-databind`.

## Coût et pièges
Java requis : JDK 8 pour la 2.x, JDK 17 pour la 3.x. Le passage en 3.x change le paquet Java et impose les builders ; Android SDK 34 minimum en 3.0.

## Ce que ce n'est pas
Pas limité au JSON, mais les autres formats exigent leurs propres parseurs. Aucun intérêt en Python.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À garder en tête si une chaîne de données passe par la JVM (Spark, Kafka) : c'est la brique JSON à connaître, inutile autrement.

