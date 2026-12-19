---
schema: 1
depot: IntersectMBO/cardano-db-sync
source_readme_sha: 67bad9d6a49eb370
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [beaucoup de RAM, Docker, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# IntersectMBO/cardano-db-sync

> Service qui suit la blockchain Cardano et l'écrit dans PostgreSQL pour interroger la chaîne en SQL.

## Le problème
Lire l'historique d'une blockchain nœud par nœud est lent ; on veut des requêtes SQL sur blocs, transactions et soldes.

## Ce que ça fait vraiment
Se connecte à un `cardano-node` local par socket Unix, récupère les blocs, tient à jour son état de registre (ledger) et insère les données dans une base PostgreSQL normalisée, prévue pour un accès en lecture seule. Composants : `cardano-db` (schéma), `cardano-db-tool` (migrations) et `cardano-db-sync`. Il gère les retours en arrière de chaîne.

## Comment c'est branché
```mermaid
flowchart TD
  N["Cardano Node"] --> S["Unix Domain Socket"]
  S --> CS["Chain Sync Protocol"]
  CS --> DBS["Cardano DB Sync"]
  DBS --> ERA["Era-specific Handlers"]
  ERA --> DBI["Database Interface"]
  DBI --> PG["PostgreSQL Database"]
```

## Essayer
```bash
# Le README renvoie à doc/ : static binaries, Nix, compilation ou docker-compose
# (doc/docker.md), puis doc/running.md pour le lancement.
# Il demande de construire depuis le dernier tag de version, pas depuis master.
```

## Coût et pièges
Mainnet : 64 Go de RAM, 4 coeurs, 700 Go de disque, 60 000 IOPS, base d'environ 438 Go. Il faut aussi un cardano-node synchronisé, soit un service tiers à faire tourner.

## Ce que ce n'est pas
Pas une application utilisateur : c'est une brique d'infrastructure pour développeurs blockchain. La base ne stocke pas les signatures cryptographiques.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : indexeur blockchain très gourmand en ressources, utile seulement pour de l'analyse de données Cardano.

