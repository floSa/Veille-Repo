---
schema: 1
depot: facebook/zstd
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

# facebook/zstd

> **Implémentation de référence** de Zstandard, compresseur sans perte, pour développeurs et ingénieurs data.

## Le problème
Stocker et transférer de gros volumes coûte cher.
Les compresseurs anciens ralentissent les pipelines.

## Ce que ça fait vraiment
Offre une API C et la commande `zstd`, avec niveaux normaux et négatifs `--fast`.
Découpe en blocs, codage entropique, compression multithread et dictionnaires entraînés.
Inclut un décodeur des anciens formats, un enveloppe compatible zlib et un format à accès aléatoire en contribution.

## Comment c'est branché
```mermaid
flowchart TD
  U["zstdcli.c"] --> F["fileio.c"]
  F --> A["zstd.h"]
  A --> C["zstd_compress.c"]
  A --> D["zstd_decompress.c"]
  C --> M["zstdmt_compress.c"]
  M --> P["pool.c"]
```

## Essayer
```bash
conan install --requires="zstd/[*]" --build=missing
cmake -S . -B build-cmake
cmake --build build-cmake
```

## Coût et pièges
Gratuit, double licence BSD ou GPLv2 à confirmer.
`make` est le build de référence ; les autres systèmes peuvent dériver légèrement.

## Ce que ce n'est pas
Pas un outil d'archivage ni de sauvegarde.
Sur les petits fichiers sans dictionnaire, le gain reste limité.

## Alternatives
- zlib : compatibilité la plus large, plus lent ici.
- lz4 : priorité à la vitesse.

## Pour toi
À adopter : compression par défaut raisonnable pour parquet, logs et archives de modèles.

