---
schema: 1
depot: hui-z/image_gallery_saver
source_readme_sha: 24146d1f97ca0b8e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# hui-z/image_gallery_saver

> **Plugin Flutter qui enregistre images et fichiers dans la galerie Android ou iOS.**

## Le problème
Le plugin `image_picker` permet de choisir une image de la galerie mais pas d'en enregistrer une.

## Ce que ça fait vraiment
L'API Dart envoie des octets ou un chemin de fichier au code natif, Kotlin sur Android et Swift sur iOS, qui écrit dans la galerie. Gère images, vidéos et gif, avec qualité et nom en option.

## Comment c'est branché
```mermaid
flowchart TD
  EX["example/lib/main.dart"] --> API["image_gallery_saver.dart"]
  API --> KT["ImageGallerySaverPlugin.kt"]
  API --> SW["SwiftImageGallerySaverPlugin.swift"]
  MAN["AndroidManifest.xml"] --> KT
  POD["image_gallery_saver.podspec"] --> SW
```

## Essayer
Aucune commande documentée : on ajoute `image_gallery_saver` aux dépendances du `pubspec.yaml`.

## Coût et pièges
Permissions à déclarer : description photo sur iOS, stockage sur Android. Pas de push depuis août 2024, 207 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un sélecteur d'images ni un gestionnaire de permissions. Le support des versions récentes des systèmes est non documenté.

## Alternatives
Aucune nommée pour le même usage dans le README.

## Pour toi
Ignorer, car c'est un utilitaire mobile peu entretenu, inutile hors d'une application Flutter.

