---
schema: 1
depot: vayun-mathur/Modern-Apps
source_readme_sha: 5573f3b0152f73cf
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

# vayun-mathur/Modern-Apps

> **Suite d'applications Android libres** pour remplacer l'écosystème Google ou Apple au quotidien.

## Le problème
Les applications de base d'un téléphone viennent souvent d'écosystèmes propriétaires.
Les remplaçantes libres sont dispersées et d'apparence inégale.

## Ce que ça fait vraiment
Un dépôt unique regroupe des applications Kotlin Jetpack Compose : agenda, photos, fichiers, YouPipe, partage de position, jeux.
Plusieurs sont encore en cours ou annoncées, dont Maps et Communicate.
Les bibliothèques partagées couvrent l'interface, les cartes et des modèles locaux, et un magasin MA les distribue.

## Comment c'est branché
```mermaid
flowchart TD
  gradle["build.gradle.kts et Cargo.toml"] --> lib["library/ui"]
  lib --> maps["maps/src"]
  lib --> photos["photos/src"]
  libmap["library/map"] --> maps
  libml["library/ml"] --> photos
  appstore["appstore/src"] --> maps
  youpipe["youpipe/extractor"] --> appstore
```

## Essayer
Aucune commande. Le README recommande le MA App Store, ou le dépôt F-Droid `https://maproj.org/fdroid`.

## Coût et pièges
Gratuit, Android 12 et 64 bits en général. Vérifier l'empreinte du certificat publiée dans le README.
Certaines applications système ne fonctionnent que sous MAOS.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation ni un écosystème fermé.
La liste inclut des applications pas encore disponibles.

## Alternatives
Aucune nommée comme remplacement ; Material-Suite est l'ancien projet de l'auteur.

## Pour toi
À ignorer pour le travail, car c'est un choix de téléphone personnel et non un outil data ou MLOps.

