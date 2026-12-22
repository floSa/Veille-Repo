---
schema: 1
depot: filegator/filegator
source_readme_sha: e9e7258986e14611
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# filegator/filegator

> **Gestionnaire de fichiers web** auto-hébergé et multi-utilisateurs, pour équipes partageant des dossiers.

## Le problème
Partager et déposer des fichiers sur un serveur sans ouvrir de FTP ni recourir à un cloud tiers.
Chaque utilisateur doit avoir ses droits et son dossier.

## Ce que ça fait vraiment
Copie, déplacement, édition, aperçu, zip et upload par morceaux avec pause et reprise.
Stockage interchangeable via Flysystem : local, FTP, S3, Dropbox, Azure Blob.
Authentification par fichier JSON, base de données ou WordPress, avec rôles.
Interface Vue et API PHP, sans base de données obligatoire.

## Comment c'est branché
```mermaid
flowchart TD
  views["frontend/views/"] --> api["frontend/api/api.js"]
  api --> idx["index.php"]
  idx --> app["backend/App.php"]
  app --> rt["routes.php"]
  rt --> ctl["FileController"]
  ctl --> auth["Auth/Adapters"]
  ctl --> sto["Storage/Filesystem.php"]
```

## Essayer
```bash
docker run --rm -p 8080:8080 filegator/filegator:v7
# http://127.0.0.1:8080, identifiants admin/admin123
```

## Coût et pièges
Gratuit (MIT). Changer le mot de passe par défaut avant toute exposition.
La version 8 est annoncée ; les liens d'hébergement du README peuvent être affiliés.

## Ce que ce n'est pas
Pas un outil de synchronisation.
Ni liens symboliques ni changement de propriétaire, et les dossiers très remplis ralentissent.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour donner à des non-techniciens un accès à un bucket S3 de dépôt de données, sans écrire d'interface.

