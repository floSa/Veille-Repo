---
schema: 1
depot: marcpope/borgbackupserver
source_readme_sha: 2c24c6ed443bdff1
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# marcpope/borgbackupserver

> **Interface web auto-hébergée pour piloter les sauvegardes BorgBackup de plusieurs machines.**

## Le problème
Gérer BorgBackup à la main sur plusieurs postes rend les planifications et les échecs difficiles à suivre.

## Ce que ça fait vraiment
Un agent interroge le serveur en HTTPS et sauvegarde par SSH en mode ajout seul. Restauration fichier par fichier grâce à un catalogue ClickHouse, pré-dumps MySQL et PostgreSQL, copie S3, alertes et métriques Prometheus.

## Comment c'est branché
```mermaid
flowchart TD
  AG["bbs-agent.py"] --> API["AgentApiController.php"]
  API --> QM["QueueManager.php"]
  SC["scheduler.php"] --> SS["SchedulerService.php"]
  SS --> QM
  QM --> BC["BorgCommandBuilder.php"]
  CI["CatalogImporter.php"] --> CH["Core/ClickHouse.php"]
```

## Essayer
Aucune commande d'installation dans le README : deux guides sur le Wiki (serveur Ubuntu ou Docker).

## Coût et pièges
Prévois serveur, stockage, MySQL 8 et ClickHouse ; S3 facturé à part. Projet récent (début 2026) pour des données critiques : teste la restauration. Licence non identifiée.

## Ce que ce n'est pas
Ce n'est pas un moteur de sauvegarde : il orchestre BorgBackup. Les agents ne peuvent pas supprimer d'archives ; l'élagage se fait côté serveur.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller si tu gères des postes ou serveurs de calcul à sauvegarder ; les métriques Prometheus sont bien pensées.

