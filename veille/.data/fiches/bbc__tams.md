---
schema: 1
depot: bbc/tams
source_readme_sha: 1dd56f130a1eb5a0
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# bbc/tams

> **Spécification d'API** d'un magasin de médias immuables adressés par le temps, pour la diffusion.

## Le problème
Les médias en fichiers ou en flux obligent à copier les données pour chaque montage.

## Ce que ça fait vraiment
Définit en OpenAPI des flux immuables, repérés par identifiant et plage de temps.
Sépare métadonnées (par exemple DynamoDB) et objets médias (par exemple S3).
Permet de recomposer des clips par référence ; des scripts Python montrent ingestion et lecture.

## Comment c'est branché
```mermaid
flowchart TD
  SC["api/schemas/flow-segment.json"] --> YA["TimeAddressableMediaStore.yaml"]
  AD["docs/adr/0007"] --> YA
  IH["examples/ingest_hls.py"] --> CL["examples/utils/client.py"]
  OF["examples/outgest_file.py"] --> CL
  CL --> YA
  AZ["authz_proxy/api.py"] --> YA
```

## Essayer
```bash
make lint
make render
make mock-server-up
```

## Coût et pièges
Spécification gratuite, Apache-2.0. Les cibles demandent Docker, avec certaines images x86-64 seulement. Un serveur réel coûtera en stockage cloud.

## Ce que ce n'est pas
Ce n'est pas un serveur utilisable : seulement l'API et un mock.
L'autorisation est laissée à l'implémenteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si tu manipules de la vidéo à grande échelle : le partage métadonnées contre objets et la copie à l'écriture sont des modèles utiles.

