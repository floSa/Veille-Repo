---
schema: 1
depot: hectorqin/reader
source_readme_sha: 45bfeb4a50654c2a
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# hectorqin/reader

> **Bibliothèque auto-hébergée** de livres, films, séries, musique et livres audio.

## Le problème
Les collections personnelles sont éparpillées entre applications, sans progression commune entre appareils.

## Ce que ça fait vraiment
Sert des EPUB, TXT, mangas et médias depuis des dossiers, OPDS ou OpenList.
Complète les fiches via TMDB et MusicBrainz, avec confirmation.
Synchronise étagères, notes et progression entre comptes ; client web et Android.
Les fichiers médias sont lus sans être modifiés.

## Comment c'est branché
```mermaid
flowchart TD
  android["android/app"] --> web["web/src"]
  web --> server["server/src/main.ts"]
  compose["docker-compose.yml"] --> docker["server/Dockerfile"]
  docker --> server
  tests["server/test"] --> server
```

## Essayer
Aucune commande dans le README : préparer Docker Compose, un dossier de livres et un de données, puis ouvrir le port 5888.

## Coût et pièges
Gratuit, AGPL-3.0. Le premier compte inscrit devient administrateur : le créer avant d'exposer le service.
README en chinois. Image publiée sous `hectorqin/reader-pro`.

## Ce que ce n'est pas
Aucun transcodage audio ou vidéo, PDF en consultation simple, pas de `.cbr` ni de `.rar`.
Pas de client iOS ni de bureau.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : médiathèque de loisir, sans lien avec la data ou l'IA.

