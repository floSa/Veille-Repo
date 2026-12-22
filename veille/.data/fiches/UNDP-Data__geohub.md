---
schema: 1
depot: UNDP-Data/geohub
source_readme_sha: 2ff1b834b9b0047c
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Node, Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: surveiller
---

# UNDP-Data/geohub

> **Portail de visualisation géospatiale** du PNUD : cartes, jeux de données, récits et tableaux de bord.

## Le problème
Publier et explorer des données géographiques demande de relier tuiles, catalogues, stockage et interface.

## Ce que ça fait vraiment
Application SvelteKit avec API serveur, base PostgreSQL (Drizzle) et stockage Azure Blob.
S'appuie sur pg_tileserv, un serveur de rasters COG et des catalogues STAC.
Un service distinct produit des images de cartes statiques.
Monorepo pnpm avec composants réutilisables et manifestes Kubernetes.

## Comment c'est branché
```mermaid
flowchart TD
UI["Interface GeoHub"] --> API["routes API"]
API --> SRV["lib/server"]
SRV --> DB["PostgreSQL"]
SRV --> BL["Azure Blob"]
SRV --> GEO["pg_tileserv, cogserver, STAC"]
API --> IMG["static-image-api"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Pile à plusieurs services et stockage Azure à ta charge.
Les traitements d'ingestion sont dans d'autres dépôts.

## Ce que ce n'est pas
Pas une bibliothèque de cartographie prête à intégrer.
Pas un système SIG complet de bureau.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller si tu fais de la donnée géospatiale, pour l'architecture STAC et tuiles ; sinon trop lourd à exploiter.

