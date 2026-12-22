---
schema: 1
depot: tukaani-project/xz
source_readme_sha: 63835489293d61f4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# tukaani-project/xz

> **Bibliothèque et outils de compression** au format .xz, avec une API proche de zlib.

## Le problème
gzip compresse moins, et les paquets distribués à grande échelle gagnent à être plus petits.

## Ce que ça fait vraiment
`liblzma` enchaîne des filtres (LZMA2, BCJ) avec contrôle d'intégrité ; la commande `xz` imite la syntaxe de gzip.
Fichiers typiquement 30 % plus petits que gzip, compression multithread, décompression rapide.

## Comment c'est branché
```mermaid
flowchart TD
  M["xz/main.c"] --> C["xz/coder.c"]
  C --> API["api/lzma.h"]
  API --> S["stream_encoder.c"]
  S --> L["lzma2_encoder.c"]
  L --> R["range_encoder.h"]
  S --> K["crc32_fast.c"]
```

## Essayer
```bash
./autogen.sh
mkdir tmp-build
cd tmp-build
../configure --disable-shared --enable-debug --prefix=$PWD/inst
make -j"$(nproc)" install
```

## Coût et pièges
L'encodage maximal coûte du CPU et des centaines de Mo de RAM.
Les licences varient par fichier (0BSD, LGPL, GPL) : lire `COPYING`.

## Ce que ce n'est pas
La décompression multithread est annoncée comme non prise en charge dans ce README.
Ce n'est pas la meilleure option quand la vitesse de compression prime.

## Alternatives
- 7-Zip ou p7zip : cités, lisent le format .xz sur d'autres systèmes.
- XZ Embedded : cité, implémentation limitée pour l'embarqué.

## Pour toi
À utiliser comme brique système déjà présente pour archiver datasets et modèles, en installant depuis les paquets de ta distribution.

