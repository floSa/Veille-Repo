---
schema: 1
depot: meta/zstd
source_readme_sha: a93d4d36c00b4446
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: adopter
---

# meta/zstd

> **Compresseur sans perte** rapide, en bibliothèque C et en ligne de commande, pour tous les développeurs.

## Le problème
gzip coûte du temps pour un taux moyen.
Les petits objets se compressent mal faute de contexte.

## Ce que ça fait vraiment
Compresse au format zstd, documenté dans la RFC8878, avec un compromis vitesse et taux réglable.
La vitesse de décompression reste stable quel que soit le niveau.
Un mode d'entraînement crée un dictionnaire pour les petites données.
La CLI produit et lit aussi gz, xz et lz4.

## Comment c'est branché
```mermaid
flowchart TD
  C["lib/common"] --> E["zstd_compress.c"]
  C --> D["zstd_decompress.c"]
  Z["zdict.c"] --> A["lib/zstd.h"]
  E --> A
  D --> A
  A --> F["fileio.c"]
  F --> CLI["zstdcli.c"]
```

## Essayer
```bash
zstd --train FullPathToTrainingSet/* -o dictionaryName
zstd -D dictionaryName FILE
cmake -S . -B build-cmake
cmake --build build-cmake
```

## Coût et pièges
Gratuit. Double licence BSD ou GPLv2 selon le README, non reconnue par GitHub.
Un dictionnaire doit être conservé pour décompresser.

## Ce que ce n'est pas
Pas un format d'archive multi-fichiers, ni un chiffrement.
Les chiffres du README viennent d'un banc précis et varient avec les données.

## Alternatives
- lz4 : décompression nettement plus rapide, taux plus faible.
- brotli : taux proche dans le tableau, mais plus lent.

## Pour toi
À adopter pour tes jeux de données et artefacts : bon compromis vitesse et taux, format stable.

