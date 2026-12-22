---
schema: 1
depot: google/gson
source_readme_sha: 99334a8b8b2cb359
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

# google/gson

> **Bibliothèque Java** convertissant objets et JSON, y compris pour des classes sans code source.

## Le problème
Sérialiser des objets Java quelconques en JSON sans annotations ni code écrit à la main.

## Ce que ça fait vraiment
Elle offre `toJson()` et `fromJson()`, gère largement les génériques et les représentations personnalisées.
`GsonBuilder` configure l'instance, qui choisit un `TypeAdapter` par type, avec lecture et écriture en flux.
Des modules ajoutent des adaptateurs (extras, protobuf).

## Comment c'est branché
```mermaid
flowchart TD
  B["GsonBuilder.java"] --> G["Gson.java"]
  G --> A["TypeAdapter.java"]
  A --> R["ReflectiveTypeAdapterFactory.java"]
  A --> T["TypeAdapters.java"]
  R --> J["JsonReader et JsonWriter"]
  P["ProtoTypeAdapter"] --> A
```

## Essayer
```bash
mvn clean verify
```
Pour l'utiliser, ajouter la dépendance `com.google.code.gson:gson:2.15.0` (Gradle ou Maven).

## Coût et pièges
Gratuit, Apache-2.0. Java 8 ou plus ; la compilation demande un JDK 17 à 25.
Sur Android, la réflexion pose des plantages après obfuscation.

## Ce que ce n'est pas
Projet en maintenance : correctifs, pas de grandes nouveautés.
Pas adapté à Kotlin ou Scala ; pas un produit officiellement supporté par Google.

## Alternatives
- Kotlin Serialization : génération de code, recommandé pour Android.

## Pour toi
À ignorer : sérialisation Java mature mais en maintenance, hors d'une pile data et IA centrée sur Python.

