---
schema: 1
depot: ghostfolio/ghostfolio
source_readme_sha: f11c352a5b5b0105
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# ghostfolio/ghostfolio

> **Application web de suivi** de patrimoine (actions, ETF, cryptos), auto-hébergeable.

## Le problème
Suivre des positions réparties sur plusieurs plateformes finit en tableur fragile.

## Ce que ça fait vraiment
Enregistre transactions et comptes, calcule la performance et signale des risques statiques.
Import et export, API REST avec jeton, serveur MCP expérimental.
Angular et NestJS, avec PostgreSQL, Prisma et Redis.

## Comment c'est branché
```mermaid
flowchart TD
  CL["apps/client Angular"] --> API["apps/api NestJS"]
  CL --> UI["libs/ui"]
  API --> COM["libs/common"]
  API --> PR["prisma/schema.prisma"]
  DK["docker-compose.yml"] --> API
  IA["Client MCP"] --> API
```

## Essayer
```bash
cp .env.example .env
docker compose -f docker/docker-compose.yml up -d
```
Puis ouvrir http://localhost:3333.

## Coût et pièges
Auto-hébergé gratuit ; l'offre Premium hébergée est payante.
Le premier compte créé devient administrateur.

## Ce que ce n'est pas
Pas un courtier ni un conseiller financier : aucun ordre passé.
OIDC, MCP et plusieurs API restent expérimentaux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : exemple utile de serveur MCP avec permissions fines sur données sensibles, et outil personnel si tu investis.

