---
schema: 1
depot: libjpeg-turbo/libjpeg-turbo
source_readme_sha: bd71f6ebae1c151e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# libjpeg-turbo/libjpeg-turbo

> **Codec JPEG accéléré par instructions SIMD**, compatible avec libjpeg, pour développeurs d'applications d'images.

## Le problème
Compresser et décompresser des JPEG avec libjpeg classique coûte du temps processeur à grande échelle.

## Ce que ça fait vraiment
Implémente les API libjpeg (compatible v6b, émulation v7 et v8) et TurboJPEG.
Accélère le JPEG baseline et progressif avec du SIMD x86 et NEON.
Décode directement vers des tampons BGR, RGBA et autres ordres de pixels.
Fournit les outils `cjpeg` et `djpeg`.

## Comment c'est branché
```mermaid
flowchart TD
  TJ["src/turbojpeg.c"] --> LJ["src/jpeglib.h"]
  CJ["src/cjpeg.c"] --> LJ
  DJ["src/djpeg.c"] --> LJ
  LJ --> HUF["jchuff.c / jdhuff.c"]
  HUF --> DCT["jfdctint.c / jidctint.c"]
  DCT --> JS["simd/jsimd.h"]
```

## Essayer
Aucune commande d'installation dans le README ; voir `BUILDING.md`. Option citée :
```bash
cmake -DWITH_JPEG8=1
```

## Coût et pièges
Licences de type BSD à vérifier dans `LICENSE.md`.
Les marqueurs de redémarrage et la DCT rapide à qualité 98-100 font chuter les performances. Valgrind et MSan peuvent donner des faux positifs.

## Ce que ce n'est pas
Pas compatible avec l'ABI libjpeg v9.
La sortie peut différer légèrement de libjpeg v7 et v8 dans certains cas.

## Alternatives
Aucune alternative en dépôt nommée ; le README compare à libjpeg.

## Pour toi
À surveiller : brique utile si le décodage d'images limite un pipeline d'entraînement, même si on la consomme surtout à travers d'autres bibliothèques.

