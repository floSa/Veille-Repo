---
schema: 1
depot: libarchive/libarchive
source_readme_sha: 158527b45cc55cce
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

# libarchive/libarchive

> **Bibliothèque C de lecture et écriture d'archives en flux**, avec outils tar et cpio.

## Le problème
Gérer chaque format d'archive et de compression séparément multiplie le code et les dépendances.

## Ce que ça fait vraiment
Une même API pour tous les formats, avec détection automatique en lecture.
Traite en une passe des archives plus grandes que le disque.
Fournit `bsdtar`, `bsdcpio`, `bsdcat` et `bsdunzip`.

## Comment c'est branché
```mermaid
flowchart TD
  T["bsdtar"] --> C["libarchive Core API"]
  CP["bsdcpio"] --> C
  C --> E["archive_entry.c"]
  C --> V["archive_virtual.c"]
  C --> F["Format Modules"]
  C --> FL["Filter Modules"]
```

## Essayer
Aucune commande documentée ; la compilation est décrite dans INSTALL (`cmake` ou `configure`).

## Coût et pièges
Pas d'accès aléatoire ni de modification sur place. La bibliothèque ne verrouille rien, et `archive_write_disk_header()` n'est pas sûre entre fils d'exécution sur POSIX.

## Ce que ce n'est pas
Pas un paquet Python. Ne pas l'utiliser pour modifier une archive existante.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À connaître si tu lis de gros jeux de données archivés en flux ; sinon la bibliothèque standard Python suffit.

