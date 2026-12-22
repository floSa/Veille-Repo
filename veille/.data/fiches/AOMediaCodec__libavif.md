---
schema: 1
depot: AOMediaCodec/libavif
source_readme_sha: 024793c8d8ff345a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# AOMediaCodec/libavif

> **Bibliothèque C AVIF** avec outils d'encodage et décodage, pour qui traite des images.

## Le problème
Lire et écrire le format AVIF demande de gérer codecs AV1, profondeurs et couleurs.

## Ce que ça fait vraiment
Encode et décode tous les formats YUV et profondeurs AV1, avec alpha.
Fournit `avifenc` et `avifdec`.
Codecs au choix : libaom, dav1d, libgav1, rav1e, SVT-AV1.

## Comment c'est branché
```mermaid
flowchart TD
  K["avifenc.c et avifdec.c"] --> A["avif.h"]
  A --> B["read.c"]
  A --> C["write.c"]
  B --> E["codec_dav1d.c"]
  C --> D["codec_aom.c"]
  C --> H["reformat.c"]
  H --> J["libyuv"]
```

## Essayer
```bash
sudo apt install libavif-dev
avifenc -q 75 input.[jpg|png|y4m] output.avif
avifdec output.avif decoded.png
```

## Coût et pièges
En compilant, aucun codec AV1 n'est activé par défaut : en choisir un. libyuv est recommandé pour la vitesse.

## Ce que ce n'est pas
Pas un codec AV1 en soi.
Pas un visionneur ni une bibliothèque Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si vous stockez de gros jeux d'images : AVIF avec `avifenc` se teste vite, mais mesurez l'effet sur vos modèles avant de convertir.

