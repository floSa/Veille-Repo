---
schema: 1
depot: square/moshi
source_readme_sha: 45c664b72a8cb824
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# square/moshi

> **Bibliothèque JSON pour Java, Kotlin et Android**, avec adaptateurs de types composables.

## Le problème
Convertir du JSON en objets à la main est verbeux, et les erreurs sont difficiles à localiser.

## Ce que ça fait vraiment
Sérialise et désérialise les classes, adaptateurs `@ToJson` et `@FromJson`, noms personnalisés par `@Json`.
Kotlin par réflexion ou génération de code KSP.
Les erreurs indiquent le chemin du champ fautif. S'appuie sur Okio.

## Comment c'est branché
```mermaid
flowchart TD
  ADP["moshi-adapters"] --> CORE["moshi/src"]
  KT["moshi-kotlin"] --> CORE
  GEN["moshi-kotlin-codegen"] --> KT
  TEST["moshi-kotlin-tests"] --> GEN
  EX["examples/src"] --> CORE
```

## Essayer
Aucune commande shell documentée. Dépendances Gradle :
```bash
implementation("com.squareup.moshi:moshi-kotlin:2.0.0-alpha.1")
ksp("com.squareup.moshi:moshi-kotlin-codegen:2.0.0-alpha.1")
```

## Coût et pièges
Sans constructeur sans argument, les valeurs par défaut Java sont ignorées.
La réflexion Kotlin ajoute environ 2,5 Mio. Les versions citées sont des alpha.

## Ce que ce n'est pas
Moins configurable que Gson et sans modèle `JsonElement`.
Aucun adaptateur de date fourni d'office dans le noyau.

## Alternatives
Le README cite Gson, vers lequel la migration est simple, sans lien de dépôt exploitable.

## Pour toi
À ignorer : outil JVM et Android, alors que Pydantic couvre ce besoin côté Python.

