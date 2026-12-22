---
schema: 1
depot: coil-kt/coil
source_readme_sha: ce0a846f0637ff4e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# coil-kt/coil

> **Chargement d'images** en Kotlin pour Android et Compose Multiplatform.

## Le problème
Télécharger, mettre en cache et redimensionner des images à la main provoque lenteurs et excès de mémoire.

## Ce que ça fait vraiment
`AsyncImage` charge une image par URL, avec caches mémoire et disque, sous-échantillonnage et annulation.
Le réseau est un module au choix (OkHttp, Ktor, HttpEngine).
Des modules séparés décodent GIF, SVG et vidéo.

## Comment c'est branché
```mermaid
flowchart TD
  CP["coil-compose-core"] --> CC["coil-core"]
  NC["coil-network-core"] --> CC
  NO["coil-network-okhttp"] --> NC
  NK["coil-network-ktor3"] --> NC
  SV["coil-svg"] --> CC
  GF["coil-gif"] --> CC
```

## Essayer
Aucune commande shell documentée : ajouter `io.coil-kt.coil3:coil-compose:3.6.3` et un module réseau aux dépendances Gradle.

## Coût et pièges
Gratuit. Sans module réseau, les URL ne se chargent pas.

## Ce que ce n'est pas
Pas une bibliothèque de traitement d'images ni de vision.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, sauf si tu écris une application Android, ce qui n'est pas un travail data ou MLOps.

