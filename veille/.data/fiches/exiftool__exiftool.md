---
schema: 1
depot: exiftool/exiftool
source_readme_sha: e13005e5431c8991
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: adopter
---

# exiftool/exiftool

> **Lecture et écriture des métadonnées** de très nombreux formats de fichiers, en ligne de commande.

## Le problème
Les métadonnées d'images, vidéos et documents sont enfouies dans des formats tous différents.

## Ce que ça fait vraiment
Script et modules Perl qui lisent, écrivent et créent EXIF, GPS, IPTC, XMP et notes constructeur.
Fonctionne sans installation depuis le dossier décompressé.
Fichiers d'arguments et de configuration pour convertir et définir des balises.

## Comment c'est branché
```mermaid
flowchart TD
  cli["exiftool"] --> core["lib/Image/ExifTool.pm"]
  core --> mods["lib/Image/ExifTool"]
  core --> args["arg_files"]
  core --> conf["config_files"]
  core --> fmt["fmt_files"]
  tests["t"] --> cli
```

## Essayer
```bash
./exiftool t/images/ExifTool.jpg
perl Makefile.PL
make test
```

## Coût et pièges
Perl 5.004 ou plus ; certains formats demandent des modules optionnels. Sous les mêmes termes que Perl, Artistic ou GPL, selon le README.

## Ce que ce n'est pas
Ce n'est pas un éditeur d'images.
Tous les formats ne sont pas modifiables : beaucoup sont en lecture seule.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter pour auditer et nettoyer les métadonnées d'un corpus d'images avant entraînement, notamment les positions GPS.

