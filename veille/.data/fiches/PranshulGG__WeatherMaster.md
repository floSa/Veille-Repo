---
schema: 1
depot: PranshulGG/WeatherMaster
source_readme_sha: 6e65729c4965231f
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# PranshulGG/WeatherMaster

> Application météo Android inspirée de celle des Pixel, pour utilisateurs de téléphones Android.

## Le problème
Retrouver la présentation météo des Pixel et choisir sa source de données sur un autre téléphone.

## Ce que ça fait vraiment
Application Android qui interroge de nombreuses sources météo, selon le code.
Des schémas de base de données indiquent un stockage local.
Les traductions passent par Crowdin.
Le README détaille très peu les fonctions.

## Comment c'est branché
```mermaid
flowchart TD
  gr["app/build.gradle.kts"] --> src["app/src"]
  lib["libs.versions.toml"] --> gr
  src --> sch["app/schemas"]
  cr["crowdin.yml"] --> src
  fl["fastlane/metadata"] --> src
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit ; la licence GPL-3.0 impose le partage des modifications distribuées.

## Ce que ce n'est pas
Pas un service météo : les données viennent de sources tierces.
Pas une bibliothèque réutilisable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : application grand public Android, sans apport pour un travail data ou IA.

