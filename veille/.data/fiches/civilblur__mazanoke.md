---
schema: 1
depot: civilblur/mazanoke
source_readme_sha: 72737a18daa40032
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# civilblur/mazanoke

> **Optimiseur d'images** exécuté dans le navigateur, auto-hébergeable, pour ne rien envoyer en ligne.

## Le problème
Les services gratuits de compression d'images reçoivent vos fichiers, avec leurs métadonnées.

## Ce que ça fait vraiment
Compresse, redimensionne et convertit entre JPG, PNG, WebP et ICO, et depuis HEIC, AVIF, TIFF, GIF, SVG.
Traitement sur l'appareil, suppression des données EXIF, fonctionnement hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  H["index.html"] --> SW["service-worker.js"]
  M["manifest.json"] --> SW
  CO["compose.yaml"] --> D["Dockerfile"]
  D --> NG["config/nginx.conf"]
  BA["basicauth.sh"] --> NG
  NG --> H
```

## Essayer
Le README donne un fichier Compose avec l'image `ghcr.io/civilblur/mazanoke:latest` sur le port 3474, ou l'ouverture directe de `index.html`.

## Coût et pièges
Gratuit. Docker est facultatif.

## Ce que ce n'est pas
Ce n'est pas un traitement par lots en ligne de commande ni une bibliothèque pour un pipeline.
Licence GPL-3.0.

## Alternatives
Aucune nommée dans le README comme remplacement.

## Pour toi
À surveiller pour convertir des images sensibles sans les exposer ; pour un jeu de données, préfère un script.

