---
schema: 1
depot: mikepenz/AboutLibraries
source_readme_sha: b61b23ad2ab8e14e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: ignorer
---

# mikepenz/AboutLibraries

> **Collecte les dépendances et licences** d'un projet Kotlin ou Android et les affiche dans l'application.

## Le problème
Tenir à la main la liste des bibliothèques et licences d'une application est long et vite faux.
La conformité en dépend.

## Ce que ça fait vraiment
Un plugin Gradle génère à la compilation un JSON des dépendances et de leurs licences.
Des modules Compose (Material 2, Material 3, Wear) l'affichent, et `core` permet de le lire par code.
Un mode strict fait échouer le build sur une licence non autorisée.
Des exports CSV et texte, et une détection des options de financement, sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config/ - libraries, licenses, funding"] --> PLUG["plugin-build/plugin"]
  PLUG --> CORE["aboutlibraries-core"]
  CORE --> COMP["aboutlibraries-compose"]
  COMP --> M2["aboutlibraries-compose-m2"]
  COMP --> M3["aboutlibraries-compose-m3"]
  M3 --> SAMP["sample/"]
```

## Essayer
```bash
./gradlew app:exportLibraries
./gradlew app:findLibraries
./gradlew :sample:desktop:run
```

## Coût et pièges
Il faut un projet Gradle (JVM, Kotlin). La récupération des licences distantes demande un jeton GitHub.
Avec AGP 9, le rétrécissement des ressources peut supprimer le JSON sans fichier keep.

## Ce que ce n'est pas
Pas un audit juridique : des dépendances de compilation seule peuvent apparaître, et les sous-dépendances natives ne sont pas résolues.
La génération n'est automatique qu'avec le plugin Android dédié.

## Alternatives
- cashapp/licensee : le README cite ce projet comme inspiration pour la collecte des licences.

## Pour toi
À ignorer : outil propre à l'écosystème Gradle et Kotlin, sans usage dans une chaîne data ou MLOps en Python.

