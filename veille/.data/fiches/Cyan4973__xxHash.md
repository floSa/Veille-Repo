---
schema: 1
depot: Cyan4973/xxHash
source_readme_sha: 3f587bbc3e907b43
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# Cyan4973/xxHash

> **Fonction de hachage non cryptographique** très rapide, portable, avec l'utilitaire xxhsum.

## Le problème
MD5 ou SHA1 sont lents pour dédupliquer ou vérifier de gros volumes quand aucune sécurité n'est requise.

## Ce que ça fait vraiment
Calcule des empreintes de 32, 64 ou 128 bits, en une fois ou en flux.
`XXH3_64bits()` est le choix recommandé ; les sorties sont identiques entre plateformes.
`xxhsum` génère et vérifie des manifestes et lance des benchmarks.
Une variante choisit les instructions vectorielles à l'exécution sur x86.

## Comment c'est branché
```mermaid
flowchart TD
  user["Terminal user"] --> cli["cli/xxhsum.c"]
  cli --> api["xxhash.h"]
  lib["Library client"] --> api
  api --> xxh3["XXH3 engine"]
  xxh3 --> disp["xxh_x86dispatch.c"]
  cli --> bench["cli/xsum_bench.c"]
```

## Essayer
```bash
make
./xxhsum -H3 README.md
vcpkg install xxhash
```

## Coût et pièges
Gratuit. La bibliothèque est en BSD 2 clauses, mais `xxhsum` en GPLv2.
Activer l'auto-vectorisation peut fortement ralentir XXH32 et XXH64.

## Ce que ce n'est pas
Pas cryptographique : ni signatures, ni mots de passe, ni résistance à un adversaire.
Les collisions restent possibles, comme pour tout hachage de taille fixe.

## Alternatives
Le README compare City64, T1ha2 et Murmur3 sans recommander de dépôt.

## Pour toi
Bon choix pour des clés de cache ou la détection de doublons dans un pipeline de données ; les liaisons dans d'autres langages sont listées sur xxhash.com.

