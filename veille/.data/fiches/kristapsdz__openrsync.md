---
schema: 1
depot: kristapsdz/openrsync
source_readme_sha: 5a5515d339743ba1
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# kristapsdz/openrsync

> **Réimplémentation de rsync** sous licence ISC, pensée d'abord pour OpenBSD.

## Le problème
rsync est sous GPL, ce qui gêne les systèmes qui veulent un équivalent sous licence permissive.

## Ce que ça fait vraiment
Synchronise des fichiers en n'envoyant que les blocs différents : empreinte rapide puis MD4. Compatible avec rsync en protocole 27, mais avec une partie seulement des options. Sur OpenBSD, `pledge` et `unveil` limitent ce que le processus peut faire.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.c"] --> CLI["client.c"]
  MAIN --> SRV["server.c"]
  SRV --> SEND["sender.c"]
  CLI --> RECV["receiver.c"]
  SEND --> FL["flist.c"]
  RECV --> FL
  SEND --> BLK["blocks.c"]
  BLK --> HASH["hash.c"]
```

## Essayer
```bash
./configure
make
make install
openrsync -rlpt host:path/to/source dest
```

## Coût et pièges
Demande zlib, et souvent `bmake` sous Linux. Hors OpenBSD, les protections ne sont pas équivalentes, l'auteur le dit pour Linux.

## Ce que ce n'est pas
Pas un remplacement complet de rsync. L'auteur avertit que les données reçues du réseau sont écrites sur le disque sans garde-fou sur les systèmes non protégés.

## Alternatives
Aucune citée dans le README hormis rsync lui-même, à préférer pour toutes les options.

## Pour toi
À surveiller : intéressant pour lire l'algorithme rsync, mais rsync reste le choix pour vos transferts de données.

