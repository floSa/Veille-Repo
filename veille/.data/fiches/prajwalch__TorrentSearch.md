---
schema: 1
depot: prajwalch/TorrentSearch
source_readme_sha: e5c1c240c753de54
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# prajwalch/TorrentSearch

> **Application Android** qui interroge plusieurs sources de torrents à la fois, pour particuliers.

## Le problème
Chercher un torrent oblige à visiter plusieurs sites, souvent encombrés.

## Ce que ça fait vraiment
Recherche en parallèle avec tri, filtres et résultats au fil de l'eau.
Ouvre les liens magnet, télécharge les fichiers .torrent et garde des favoris.
Mode sûr et branchement d'un indexeur Torznab (Jackett, Prowlarr).

## Comment c'est branché
```mermaid
flowchart TD
  CAT["libs.versions.toml"] --> APPG["app/build.gradle.kts"]
  SET["settings.gradle.kts"] --> APPG
  APPG --> SRC["app/src"]
  SRC --> SCH["app/schemas Room"]
  FL["fastlane/metadata"] --> SRC
  CL["CHANGELOG.md"] --> FL
```

## Essayer
```bash
git clone https://github.com/prajwalch/TorrentSearch.git
cd TorrentSearch
./gradlew assembleDebug
```

## Coût et pièges
Android 7.1 minimum ; JDK 17 et SDK Android pour compiler. Les versions nightly peuvent être instables.

## Ce que ce n'est pas
Pas un client torrent : il faut une application externe.
N'héberge aucun fichier ; la légalité des contenus reste à la charge de l'utilisateur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application mobile grand public, sans usage data ni MLOps.

