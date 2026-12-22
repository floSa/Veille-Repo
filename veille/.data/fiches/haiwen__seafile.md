---
schema: 1
depot: haiwen/seafile
source_readme_sha: 099045faf2f21d8c
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# haiwen/seafile

> **Stockage et synchronisation de fichiers** auto-hébergé, pour équipes soucieuses de leurs données.

## Le problème
Les services de partage cloud confient les fichiers à un tiers.

## Ce que ça fait vraiment
Les bibliothèques se synchronisent séparément, par différences, avec reprise et versions.
Chiffrement par mot de passe, partage par liens et lecteur virtuel.
Métadonnées, wiki et éditeur collaboratif sont aussi annoncés. Ce dépôt est le démon de synchronisation client.

## Comment c'est branché
```mermaid
flowchart TD
  WT["wt-monitor.c"] --> SM["sync-mgr.c"]
  SD["seaf-daemon.c"] --> SM
  SM --> HT["http-tx-mgr.c"]
  SD --> RM["repo-mgr.c"]
  RM --> CM["commit-mgr.c"]
  CM --> BM["block-mgr.c"]
  BM --> CR["seafile-crypt.c"]
```

## Essayer
Aucune commande dans le README ; il renvoie au manuel de compilation.

## Coût et pièges
Le serveur vit dans d'autres dépôts sous AGPLv3 ; le client est annoncé en GPLv2. Une offre Pro existe.

## Ce que ce n'est pas
Ce dépôt seul ne fait pas un serveur.
Pas un versionneur de jeux de données ou de modèles.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : solution d'équipe crédible pour partager des fichiers, à condition d'assumer l'exploitation.

