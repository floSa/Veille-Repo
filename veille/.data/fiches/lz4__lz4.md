---
schema: 1
depot: lz4/lz4
source_readme_sha: 8b8819c162613311
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence copyleft]
verdict: adopter
---

# lz4/lz4

> **Compression sans perte** très rapide, en bibliothèque C et ligne de commande.

## Le problème
Les compresseurs classiques coûtent trop de CPU pour les flux, caches et transferts intensifs.
On finit par ne rien compresser.

## Ce que ça fait vraiment
Compression par blocs avec un facteur d'accélération réglable, et variante LZ4_HC à meilleur ratio.
La décompression garde la même vitesse dans tous les modes (environ 5 Go/s par cœur au banc du README).
Un format de trame gère les flux de longueur arbitraire ; les dictionnaires aident les petits fichiers.
L'outil `lz4` passe par `lz4io.c` et la couche trame.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["programs/lz4cli.c"] --> IO["programs/lz4io.c"]
  IO --> FR["lib/lz4frame.c"]
  FR --> L4["lib/lz4.c"]
  FR --> HC["lib/lz4hc.c"]
  FR --> XX["lib/xxhash.c"]
```

## Essayer
```bash
make
make install
./vcpkg install lz4
```

## Coût et pièges
Gratuit. La bibliothèque est en BSD 2-Clause, mais l'utilitaire `lz4` est en GPL-2.0 ou ultérieure.
`make install` peut demander les droits root ; la plupart des distributions le proposent déjà en paquet.

## Ce que ce n'est pas
Pas le meilleur ratio : zlib et Zstandard compressent davantage dans le tableau du README.
Les chiffres viennent d'un seul cœur sur une machine et un corpus précis.

## Alternatives
facebook/zstd : meilleur ratio, au prix d'une vitesse moindre.

## Pour toi
À adopter pour les intermédiaires et caches où la vitesse compte plus que la taille, car la décompression pèse très peu.

