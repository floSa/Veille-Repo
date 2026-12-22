---
schema: 1
depot: arthenica/ffmpeg-kit
source_readme_sha: 401e45caf108625e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [archivé, licence copyleft]
verdict: ignorer
---

# arthenica/ffmpeg-kit

> **Enveloppe FFmpeg** pour applications mobiles, bureau, Flutter et React Native, désormais retirée.

## Le problème
Embarquer FFmpeg sur chaque plateforme demande de le compiler et de l'envelopper.

## Ce que ça fait vraiment
Fournit des scripts de compilation, une API par plateforme pour lancer FFmpeg et FFprobe, et des paquets précompilés.
Plusieurs variantes selon les bibliothèques incluses.
Développement arrêté, repris par FFmpegKitNext en sources seules.

## Comment c'est branché
```mermaid
flowchart TD
  SH["android.sh"] --> F["scripts/"]
  F --> A["android lib"]
  F --> AP["apple/src"]
  A --> FL["flutter"]
  AP --> FL
  A --> RN["react-native/"]
```

## Essayer
Aucune commande complète documentée ; lancer les scripts android.sh, ios.sh ou linux.sh selon le wiki.

## Coût et pièges
LGPL-3.0, GPL-3.0 si les bibliothèques GPL sont activées. Des brevets logiciels peuvent imposer des redevances.

## Ce que ce n'est pas
Plus maintenu : officiellement retiré.
Pas un remplacement de FFmpeg en ligne de commande côté serveur.

## Alternatives
FFmpegKitNext : continuation active par l'auteur d'origine.

## Pour toi
À ignorer : retiré ; pour des traitements vidéo côté serveur, FFmpeg direct suffit.

