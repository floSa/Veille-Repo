---
schema: 1
depot: rustfs/rustfs
source_readme_sha: 79b3fe470b76de0c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# rustfs/rustfs

> **Stockage objet distribué** compatible S3, écrit en Rust, pour lacs de données et IA.

## Le problème
Héberger soi-même un stockage S3 sous licence permissive, sans les contraintes de l'AGPL.

## Ce que ça fait vraiment
API S3, versionnage, chiffrement, cycle de vie, réplication et réparation.
Mode mono-nœud ou distribué avec codage à effacement, console web.
Catalogue Iceberg REST et compatibilité disque MinIO en aperçu.

## Comment c'est branché
```mermaid
flowchart TD
  C["client S3"] --> API["api/mod.rs"]
  API --> IAM["iam/lib.rs"]
  API --> O["object.rs"]
  O --> SD["set_disk/mod.rs"]
  SD --> EC["erasure/coding"]
  SD --> D["disk_store.rs"]
```

## Essayer
```bash
mkdir -p data logs
chown -R 10001:10001 data logs
docker run -d -p 9000:9000 -p 9001:9001 -v $(pwd)/data:/data -v $(pwd)/logs:/logs rustfs/rustfs:latest
```

## Coût et pièges
Changer les identifiants par défaut `rustfsadmin`. Les montages doivent appartenir à l'UID 10001. Un nœud à disque unique ne s'étend pas sur place.

## Ce que ce n'est pas
Pas un remplaçant transparent de MinIO : les objets chiffrés par MinIO sont illisibles. Les comparaisons de performance viennent de l'éditeur.

## Alternatives
MinIO : la référence à laquelle le README se compare, sous AGPL.

## Pour toi
À surveiller : candidat sérieux pour un stockage d'artefacts MLflow ou DVC, à éprouver avant d'y mettre des données critiques.

