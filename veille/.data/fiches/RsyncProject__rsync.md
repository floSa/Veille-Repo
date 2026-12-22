---
schema: 1
depot: RsyncProject/rsync
source_readme_sha: 8eb0157c57b86a43
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, licence copyleft]
verdict: adopter
---

# RsyncProject/rsync

> **Copie et synchronisation de fichiers** locales ou distantes en ne transférant que les différences.

## Le problème
Recopier de gros répertoires en entier gaspille temps et bande passante.

## Ce que ça fait vraiment
Algorithme de delta : seules les différences traversent le lien, sans avoir les deux fichiers au même endroit.
S'utilise comme scp, avec beaucoup plus d'options, via ssh ou rsh.
Mode daemon possible avec authentification et contrôle d'accès.

## Comment c'est branché
```mermaid
flowchart TD
  cs["clientserver.c"] --> auth["authenticate.c"]
  cs --> acc["access.c"]
  cs --> fl["flist.c"]
  fl --> gen["generator.c"]
  gen --> chk["checksum.c"]
  gen --> fio["fileio.c"]
```

## Essayer
```bash
rsync --help
./configure
make
make install
```

## Coût et pièges
Gratuit, sous GNU GPL selon le README. Rsync doit être présent des deux côtés, avec ssh recommandé.

## Ce que ce n'est pas
Ce n'est ni un outil de versionnement ni une synchronisation bidirectionnelle.
Le daemon public n'a pas la protection de ssh.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter : pour déplacer jeux de données et checkpoints entre machines, il reprend sans tout retransférer.

