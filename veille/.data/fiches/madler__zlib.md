---
schema: 1
depot: madler/zlib
source_readme_sha: 717b18319152b268
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: adopter
---

# madler/zlib

> **La bibliothèque C de compression** deflate, zlib et gzip, pour développeurs de tous systèmes.

## Le problème
Compresser des données de façon portable et interopérable sans réimplémenter deflate.
Sans format commun, les fichiers ne s'échangent pas entre outils.

## Ce que ça fait vraiment
Implémente les formats des RFC 1950 à 1952, avec une API unique dans `zlib.h`.
Compression (`deflate.c`), décompression (`inflate.c`) et lecture ou écriture de fichiers gzip (`gz*`).
Le code est sûr entre threads, avec les réserves de la FAQ, et sans code tiers dans le cœur.
`contrib/` ajoute notamment la lecture de ZIP (minizip), non supporté.

## Comment c'est branché
```mermaid
flowchart TD
  api["zlib.h"] --> def["deflate.c"]
  api --> inf["inflate.c"]
  api --> gz["gzlib.c"]
  def --> trees["trees.c"]
  def --> sum["adler32.c et crc32.c"]
  inf --> sum
  zip["contrib/minizip"] --> api
```

## Essayer
```bash
./configure; make test
make install
```

## Coût et pièges
Gratuit, usage commercial permis selon la notice du README ; GitHub n'identifie pas la licence.
Sous Windows, utiliser les makefiles de `win32/` ou `contrib/vstudio/`.

## Ce que ce n'est pas
Ce n'est pas un outil d'archive : le ZIP relève de `contrib/`, sans support.
Ce n'est pas un compresseur récent à haut débit.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter sans rien faire de spécial : le module `zlib` de Python s'appuie dessus, donc tes fichiers gzip en dépendent déjà.

