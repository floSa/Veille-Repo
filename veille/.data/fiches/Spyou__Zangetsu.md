---
schema: 1
depot: Spyou/Zangetsu
source_readme_sha: f36d89efe09716b3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Spyou/Zangetsu

> Application Android, TV et iOS pour suivre et consulter animés, films, mangas et romans.

## Le problème
Listes, historique et progression se dispersent entre plusieurs applications et appareils.

## Ce que ça fait vraiment
Trois modes (vidéo, manga, roman), chacun avec ses sources et son lecteur, et une interface TV pour télécommande.
Synchronise progression et listes avec des services comme AniList et Simkl.
Les sources passent par des extensions tierces ; l'application se met à jour depuis GitHub.

## Comment c'est branché
```mermaid
flowchart TD
  USER["Utilisateur"] --> CAT["Découverte"]
  CAT --> EXT["AniyomiSourceManager.kt"]
  CAT --> MAN["MihonSourceManager.kt"]
  USER --> PLAY["ExoPlayerView.kt"]
  USER --> SYNC["SyncAPI.kt"]
  SYNC --> ANI["AniListApi.kt"]
  SYNC --> SIM["SimklApi.kt"]
```

## Essayer
Aucune commande documentée : télécharger l'APK adapté depuis les GitHub Releases.

## Coût et pièges
Gratuit. La légalité du contenu dépend des extensions choisies, dont la responsabilité t'incombe.

## Ce que ce n'est pas
Ce n'est pas un service de streaming : il n'héberge ni ne fournit de contenu ni d'extensions.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : application de loisir, avec un risque juridique lié aux extensions tierces.

