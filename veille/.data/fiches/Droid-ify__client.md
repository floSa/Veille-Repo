---
schema: 1
depot: Droid-ify/client
source_readme_sha: a71904f30937ba9d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Droid-ify/client

> **Client Android alternatif pour parcourir et installer des applications depuis des dépôts F-Droid.**

## Le problème
Installer et mettre à jour des applications libres hors du Play Store demande un client de dépôts.

## Ce que ça fait vraiment
Parcourt et installe depuis des dépôts F-Droid, avec ajout de dépôts personnalisés.
Met à jour en arrière-plan et permet la consultation hors ligne après synchronisation.
Installe par session, root ou Shizuku.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> APP["app/build.gradle.kts"]
  CAT["libs.versions.toml"] --> APP
  APP --> SRC["app/src"]
  SRC --> SCH["app/schemas"]
  SRC --> META["metadata"]
```

## Essayer
```sh
git clone https://github.com/Droid-ify/client droidify
cd droidify
./gradlew assembleRelease
```

## Coût et pièges
Gratuit sous GPL-3.0. La signature des versions F-Droid peut différer de celle annoncée.
La source migre vers Codeberg ; GitHub n'est plus qu'un miroir.

## Ce que ce n'est pas
Pas un dépôt d'applications : c'est un client.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utilitaire Android personnel, sans lien avec un travail data ou IA.

